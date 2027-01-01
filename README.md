# sangria

![Blood 0.0.30](https://img.shields.io/badge/Blood-0.0.30-b91c1c?style=flat-square)
![Tests 41 passing](https://img.shields.io/badge/tests-41%20passing-15803d?style=flat-square)
![Platform linux/amd64](https://img.shields.io/badge/platform-linux%2Famd64-1d4ed8?style=flat-square)
![Status experimental](https://img.shields.io/badge/status-experimental-9a3412?style=flat-square)

WhatsApp Web Multi-Device client library written in [Blood](https://blood-lang.org) (`0.0.30`).

`sangria` implements framing, Noise XX handshake, Signal 1:1 and Sender Keys, binary node and protobuf codecs, media crypto, group/privacy IQ builders, and app-state verification directly in Blood without a garbage collector or headless browser. Network, clock, RNG, storage, and logging live behind Blood service effects so protocol code stays testable offline.

> [!CAUTION]
> Third-party WhatsApp clients violate WhatsApp terms and may get accounts restricted. Test only with sandbox numbers and low message rates.

## Install

Blood has no central registry; add `sangria` directly from Git in your project:

```sh
blood new my_app
cd my_app
blood pkg add github:sanzydev/sangria --branch=main --caps=Stdio
```

Or declare it in `package.blood` (along with the network/TLS/SQLite packages you need for a live WhatsApp WebSocket):

```rust
Package {
    name: "my_app"
    entry: "my_app.main"
    deps: [
        Dep { name: "sangria", source: .Git { url: "https://github.com/sanzydev/sangria.git", branch: "main" }, caps: [.Stdio] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
        Dep { name: "sql", source: .Blood, caps: [.Clock] }
        Dep { name: "sql.sqlite", source: .Blood, caps: [.Clock, .Fs, .Random, .Stdio] }
    ]
}
```

For a local checkout inside a workspace, replace `.Git { ... }` with `.Path { path: "../sangria" }`. Blood does not use `import` statements for dependencies: once `sangria` is listed in `package.blood`, its namespaces (`sangria.client`, `sangria.link`, `sangria.stanza`, `sangria.codec.proto`, `sangria.signal`, `sangria.sync`, `sangria.vault`, `sangria.model`, `sangria.kit`) work directly across your files:

```rust
namespace my_app

pub fn main() -> u8 {
    let j = sangria.model.Jid.new("6280000000000", sangria.model.DEFAULT_USER_SERVER)
    let dev = sangria.model.DeviceRecord { jid: j }
    let _ = sangria.client.SessionRuntime.new(dev)
    0u8
}
```

`sangria` only needs `caps: [.Stdio]` because `sangria.kit.ConsoleLog` writes formatted log lines to stdout; no extra `grants` are needed.

This minimal consumer setup is verified end-to-end with `blood pkg add github:sanzydev/sangria --branch=main --caps=Stdio` and `blood check`. Run `blood pkg update` to pull newer commits from `main`.

## Requirements

- Blood compiler `0.0.30` with `sql`, `sql.sqlite`, `http`, `tls`, `tls.awslc`, `proto`, and `verify`.
- Linux (`linux/amd64` tested).

```sh
blood check
blood test
```

> [!NOTE]
> Blood is pre-alpha (tested at commit `b051dfc2569e742e5c394e4d4cb4f176774282b7`). `blood test` runs 64 offline tests covering stanza/XML/wire/routing/crypto/Noise/Signal/`usync`/retry/envelope/media/group/presence/privacy/blocklist/broadcast/business/keepalive/msgsecret/tctoken/cstoken/reporting/app-state/recovery/history/newsletter/call/vault/log/runtime vectors, 6 `verify.property` fuzz tests, and 2 `verify.Model` state-machine checks. Report bugs in GitHub Issues.

Code snippets below are Blood syntax, tagged `rust` so GitHub highlights keywords and literals until Linguist supports Blood.

## Connect and Noise handshake

`sangria.link` exposes `WS_URL`, `WS_ORIGIN`, 3-byte big-endian frame encoding/decoding, `FrameSocket`, `NoiseSocket`, the Noise XX state machine, and WhatsApp certificate chain verification. Pair it with your own WebSocket transport (see `link/constants.blood`).

```rust
let eph_pub = sangria.crypto.x25519_public(eph_priv)

let nh = sangria.link.NoiseHandshake.start(
    sangria.link.NOISE_START_PATTERN,
    sangria.link.WA_CONN_HEADER[0u64..4u64],
)
nh.authenticate(eph_pub[0u64..32u64])

let hello = sangria.codec.proto.HandshakeMessage {
    client_hello: .Some(sangria.codec.proto.ClientHello {
        ephemeral: .Some(eph_pub[0u64..32u64].to_vec()),
    }),
}
let hello_frame = sangria.link.encode_frame(
    hello.encode().view_of(),
    sangria.link.WA_CONN_HEADER[0u64..4u64],
)?

let dec = sangria.link.FrameDecoder.new()
let sh_frames = dec.push(raw_server_bytes)?
let sh_msg = sangria.codec.proto.HandshakeMessage.decode(sh_frames[0].view_of())?

nh.authenticate(server_eph[0u64..32u64])
nh.mix_shared_secret(eph_priv, server_eph)?
let server_static_bytes = nh.decrypt(server_static_ct)?
nh.mix_shared_secret(eph_priv, server_static)?
let cert_bytes = nh.decrypt(cert_ct)?
sangria.link.verify_wa_cert_chain(cert_bytes.view_of(), server_static, now_sec)?

let enc_static = nh.encrypt(dev.noise_pub[0u64..32u64])?
nh.mix_shared_secret(dev.noise_priv, server_eph)?

let payload = if dev.jid.is_empty() {
    sangria.client.build_registration_payload(dev).encode()
} else {
    sangria.client.build_login_payload(dev.jid, 1i32).encode()
}
let enc_payload = nh.encrypt(payload.view_of())?
let cipher = nh.finish()?
```

After `nh.finish()`, encode outbound binary nodes with `sangria.stanza.encode_binary_node`, seal them with `cipher.encrypt_frame`, and wrap them using `encode_frame(..., empty_header)`. For stanza routing, IQ tracking, and outbound acknowledgements without wiring each branch by hand, feed decoded nodes into `sangria.client.SessionRuntime`:

```rust
let rt = sangria.client.SessionRuntime.new(dev)
let ping_iq = rt.prepare_ping_iq(now_ms)
let notices = rt.ingest_node(decoded_node)
let to_send = rt.drain_outbox()
```

`SessionRuntime` handles `success`, `iq` responses, `pair-device`, `pair-success`, `ping`, `notification` (`encrypt` and `server_sync`), `presence`, `chatstate`, `call`, `receipt` (including retry parsing), `message` acks, and `stream:error` (`515`).

You can also use `sangria.client.IqCorrelator` directly:

```rust
let corr = sangria.client.IqCorrelator.new()
let req_id = corr.register(now_ms, 30_000u64)
let _ = corr.resolve(req_id)
let expired = corr.expire_timeouts(now_ms + 31_000u64)
```

## Pairing

Generate a QR string from the server `pair-device` ref, or encode an 8-character pair code from 5 random bytes:

```rust
let qr_url = sangria.client.build_qr_data(
    ref_bytes,
    dev.noise_pub,
    dev.identity_pub,
    dev.adv_secret_key.view_of(),
)

let code = sangria.client.encode_pair_code(rand5)
```

When `pair-success` arrives, verify the ADV account signature, sign the device identity, persist the returned fields into `DeviceRecord`, and send `res.reply_node`:

```rust
let res = sangria.client.process_pair_success_node(
    iq_id,
    device_identity_bytes,
    new_jid,
    new_lid,
    platform_name,
    business_name,
    dev.adv_secret_key.view_of(),
    dev.identity_priv,
    dev.identity_pub,
    rand64,
)?
```

> [!TIP]
> Save `res.adv_details`, `res.adv_account_sig`, `res.account_sig_key`, and `res.adv_device_sig` into your store right after `pair-success`. Sending an empty `device-identity` causes companion devices to reject `pkmsg` frames and retry repeatedly.

## Devices and prekeys

Before encrypting a direct message, fetch recipient and own device lists via `usync`, then fetch prekey bundles for any device without an existing Signal session:

```rust
let usync_iq = sangria.client.build_usync_devices_iq(req_id, sid, target_jids)
let device_lists = sangria.client.parse_usync_devices_resp(usync_resp)?

let fetch_iq = sangria.client.build_prekey_fetch_iq(pk_req_id, missing_devices)
let bundles = sangria.client.parse_prekey_fetch_resp(pk_resp)?

let upload_iq = sangria.client.build_prekey_upload_iq(up_id, dev, prekey_nodes)
```

`sangria.client.compute_participant_hash` produces the `2:...` hash used for group `phash` attributes.

## Receiving messages and receipts

Parse stanza routing fields across PN, LID, hosted, group, and self-sent messages, then build acknowledgements, delivery receipts, read receipts, or retry receipts:

```rust
let node = sangria.stanza.decode_binary_node(plain.view_of())?
let ack = sangria.client.build_stanza_ack(node.clone())

let src = sangria.client.parse_message_source(node.clone(), dev.jid.user, own_lid_user)
let delivered = sangria.client.build_delivery_receipt(node, src, true)

let read_node = sangria.client.build_mark_read_node(
    src.chat,
    src.sender,
    ["MSG1", "MSG2"][0u64..2u64],
    "read",
    now_sec,
)

let retry = sangria.client.build_full_retry_receipt(
    node,
    src,
    dev,
    retry_count,
    fresh_prekey_opt,
    include_identity,
)
```

For `notification type="encrypt"`, use `sangria.client.parse_encrypt_notification` to detect low prekey counts or identity changes. Outbound payloads for retry resends fit in `sangria.client.RetryCache` (256-entry ring buffer) or SQLite.

## Sending messages

Create message IDs, marshal both the peer payload and the self-sync `DeviceSentMessage` copy, encrypt per device, and build the stanza:

```rust
let to = sangria.model.parse_jid("6280000000000@s.whatsapp.net")?
let msg = sangria.codec.proto.WaMessage { conversation: .Some("hello from sangria") }
let (msg_bytes, dsm_bytes) = sangria.client.marshal_dm_pair(to.clone(), msg.clone())
let msg_id = sangria.client.generate_message_id(now_sec, own_user, rand16)

let msg_type = sangria.client.classify_message_type(msg.clone())
let media_type = sangria.client.classify_media_type(msg.clone())
let edit_attr = sangria.client.classify_edit_attr(msg.clone())
let hide_decrypt_fail = msg_type == "reaction" || edit_attr.len() > 0u64

let enc_node = sangria.client.build_encrypt_node_with_media(
    "msg",
    ciphertext,
    0u32,
    hide_decrypt_fail,
    media_type,
)
let stanza = sangria.client.build_dm_stanza(
    msg_id,
    to,
    msg,
    participant_nodes,
    dev,
    include_identity,
    peer_recipient_pn,
    .None,
)
```

> [!IMPORTANT]
> Reactions and message edits require `decrypt-fail="hide"` on the `<enc>` node, including on retry resends. Without it, WhatsApp clients drop or ignore the reaction.

Builders for other message types:

```rust
let quoted = sangria.client.build_quoted_reply_message(
    "reply text",
    target_id,
    target_sender,
    original_msg,
    mentions,
)

let reaction = sangria.client.build_reaction_message(
    chat,
    target_sender,
    target_id,
    "👍",
    dev.jid.user,
    own_lid_user,
    now_ms,
)

let edited = sangria.client.build_edit_message(chat, target_id, "updated text", now_ms)
let revoked = sangria.client.build_revoke_message(chat, target_sender, target_id, dev.jid.user, own_lid_user)

let poll = sangria.client.build_poll_creation_message(
    "Pick a color",
    ["Red", "Green", "Blue"][0u64..3u64],
    1u32,
    message_secret_32,
)

let contact = sangria.client.build_contact_message("Alice", "BEGIN:VCARD\nFN:Alice\nEND:VCARD")
let location = sangria.client.build_location_message(lat_ieee754_bits, lon_ieee754_bits, "Central", "Main St")
```

## Media upload and download

Request upload hosts with `w:m`, encrypt the file locally, POST `prep.upload_bytes` to the returned URL, parse the JSON response, and build the protobuf message:

```rust
let mc_iq = sangria.client.build_media_conn_iq(req_id)
let mc = sangria.client.parse_media_conn_resp(mc_resp)

let prep = sangria.client.prepare_media_upload(
    file_bytes,
    media_key_32,
    sangria.client.MediaKind.Document.hkdf_info(),
)?
let upload_url = sangria.client.build_media_upload_url(
    host,
    sangria.client.MediaKind.Document.mms_type(),
    prep.file_enc_sha256,
    auth,
)
let uploaded = sangria.client.parse_upload_response_json(http_body)
let doc_msg = sangria.client.build_document_message(
    prep,
    uploaded,
    sangria.client.detect_mimetype("spec.pdf"),
    "spec.pdf",
    "Specification",
    "latest draft",
    4u32,
    now_sec_i64,
)
```

Image, video (including GIF playback), audio/PTT, and sticker builders follow the same pattern (`build_image_message`, `build_video_message`, `build_audio_message`, `build_sticker_message`). For downloads, build the URL and verify both SHA-256 digests and the truncated HMAC:

```rust
let dl_url = sangria.client.build_media_download_url(
    host,
    direct_path,
    enc_sha256,
    sangria.client.MediaKind.Image.mms_type(),
)
let plaintext = sangria.client.decrypt_and_verify_media(
    downloaded_bytes,
    media_key_32,
    sangria.client.MEDIA_IMAGE_INFO,
    enc_sha256,
    plain_sha256,
)?
```

## Groups

`client/groups.blood` builds and parses `w:g2` IQ stanzas:

```rust
let joined_iq = sangria.client.build_joined_groups_iq(req_id)
let groups = sangria.client.parse_joined_groups_resp(joined_resp)

let info_iq = sangria.client.build_group_info_iq(req_id, group_jid)
let create_iq = sangria.client.build_create_group_iq(req_id, "Team", members, 604800u32, true)
let promote_iq = sangria.client.build_update_participants_iq(req_id, group_jid, "promote", targets)
let subject_iq = sangria.client.build_group_subject_iq(req_id, group_jid, "New Name")
let topic_iq = sangria.client.build_group_topic_iq(req_id, group_jid, prev_id, new_id, "Rules")
let lock_iq = sangria.client.build_group_locked_iq(req_id, group_jid, true)
let announce_iq = sangria.client.build_group_announce_iq(req_id, group_jid, false)
let ephemeral_iq = sangria.client.build_group_ephemeral_iq(req_id, group_jid, 86400u32)

let invite_iq = sangria.client.build_group_invite_link_iq(req_id, group_jid, false)
let invite_url = sangria.client.parse_group_invite_link_resp(invite_resp)
let join_iq = sangria.client.build_join_group_link_iq(req_id, "https://chat.whatsapp.com/CODE")
```

To send a group message (`skmsg`), prepare the distribution payload, `phash` (hosted devices excluded), and ciphertext with `prepare_group_send`, then persist `plan.next_sender_key`:

```rust
let plan = sangria.client.prepare_group_send(
    group_jid.clone(),
    mut sender_key,
    msg.clone(),
    all_devices,
    devices_needing_skdm,
    pad_seed,
    rand64,
)?
let stanza = sangria.client.build_group_stanza(
    msg_id,
    group_jid,
    msg,
    skdm_participant_nodes,
    plan.skmsg_ciphertext,
    plan.phash,
    dev,
    include_identity,
    "lid",
)
let saved_sk = plan.next_sender_key.encode()
```

Inbound `sender_key_decrypt_wire` caches skipped message keys for out-of-order group delivery and persists them in `SenderKeyState.encode()` / `decode()`.

## Presence, privacy, blocklist, and lookups

```rust
let online = sangria.client.build_presence_node(true, "")
let typing = sangria.client.build_chat_state_node(chat, true, "")
let paused = sangria.client.build_chat_state_node(chat, false, "")
let presence_ev = sangria.client.parse_presence_node(in_presence_node)
let chatstate_ev = sangria.client.parse_chat_state_node(in_chatstate_node)

let priv_get = sangria.client.build_privacy_get_iq(req_id)
let priv_set = sangria.client.build_privacy_set_iq(req_id, "readreceipts", "none")
let priv_items = sangria.client.parse_privacy_settings_resp(priv_resp)
let default_timer = sangria.client.build_default_disappearing_iq(req_id, 86400u32)

let bl_get = sangria.client.build_blocklist_get_iq(req_id, "")
let bl_set = sangria.client.build_blocklist_update_iq(req_id, lid, pn, true)
let bl_items = sangria.client.parse_blocklist_resp(bl_resp)

let pic_iq = sangria.client.build_profile_picture_iq(req_id, target_jid, false, "")
let pic_info = sangria.client.parse_profile_picture_resp(pic_resp)

let check_iq = sangria.client.build_is_on_whatsapp_iq(req_id, sid, ["6280000000000"][0u64..1u64])
let results = sangria.client.parse_is_on_whatsapp_resp(check_resp)
```

## App-state sync

`sync/sync.blood` and `sync/lthash.blood` handle key expansion, mutation encryption/verification, `LtHash` updates, snapshot/patch MACs, and `w:sync:app:state` fetch IQs:

```rust
let keys = sangria.sync.expand_app_state_keys(raw_key_data)?
let (blob, content_mac) = sangria.sync.encrypt_sync_mutation(0u8, iv16, action_bytes, key_id, keys.clone())?
let (plain, verified_mac) = sangria.sync.decrypt_sync_mutation(0u8, blob.view_of(), key_id, index_mac, keys.clone())?

let next_hash = sangria.sync.update_lthash_for_mutations(base_hash, mutations, removed_macs)?
let snap_mac = sangria.sync.compute_snapshot_mac(next_hash, version, sangria.sync.PATCH_REGULAR_LOW, keys.snapshot_mac_key)
let patch_mac = sangria.sync.compute_patch_mac(snap_mac, value_macs, version, sangria.sync.PATCH_REGULAR_LOW, keys.patch_mac_key)
let fetch_iq = sangria.sync.build_appstate_fetch_iq(req_id, sangria.sync.PATCH_REGULAR_LOW, version, false)
```

`sync/actions.blood` builds `SyncActionValue` payloads (`mute`, `pin`, `archive` with automatic unpin, `markChatAsRead`, `label`) and parses `server_sync` notifications:

```rust
let pin = sangria.sync.build_pin_mutation(chat, true).to_sync_action_data()
let archive = sangria.sync.build_archive_mutations(chat, true, now_sec_i64, .None)
let notices = sangria.sync.parse_server_sync_notification(notif_node)
```

## Newsletters, calls, buttons, and history sync

```rust
let info_iq = sangria.client.build_newsletter_info_iq(req_id, nl_jid.to_string(), "JID", true)
let follow_iq = sangria.client.build_follow_newsletter_iq(req_id, nl_jid.clone())
let msgs_iq = sangria.client.build_newsletter_messages_iq(req_id, nl_jid.clone(), 20u32, 0u64)
let react = sangria.client.build_newsletter_reaction_node(nl_jid, 42u64, "👍", msg_id)

let call_ev = sangria.client.parse_call_node(call_node)
let reject = sangria.client.build_reject_call_node(own_jid, call_ev.call_creator, call_ev.call_id, msg_id)

let biz = sangria.client.build_button_biz_node(list_or_buttons_msg)
let hs = sangria.codec.proto.HistorySync.decode(inflated_bytes)?
```

## Store and logging

Use `sangria.vault.MemoryStore` for tests (device, prekeys, sessions, identities, sender keys, LID map, contacts, chat settings, app-state keys/versions, privacy tokens), or initialize SQLite with `sangria.vault.SQL_SCHEMA_V1` (16 tables).

For redacted debug output, use `sangria.stanza.format_node_xml(node, true)` and the `sangria.kit.LogSink` effect (`sangria.kit.SilentLog`, `ConsoleLog`, `render_log_line`, `mask_secret`).

## Feature status

| Area | Status | Modules |
| --- | --- | --- |
| Noise XX handshake, framing, cert check | Live tested | `link/` |
| QR and pair-code pairing, session resume | Live tested | `client/pair.blood`, `vault/` |
| Text 1:1 send/receive, reactions (`decrypt-fail="hide"`), retry, image upload | Live tested | `signal/`, `client/` |
| Media download decrypt, video/audio/doc/sticker/contact/location/quote/poll | Offline only | `client/media.blood`, `codec/proto/` |
| Groups (`w:g2`), outbound `skmsg` plan, Sender Key skipped keys & serialization | Offline only | `client/groups.blood`, `signal/` |
| `SessionRuntime` stanza router & outbox | Offline only | `client/runtime.blood` |
| Presence, privacy, blocklist, profile pic, `is_on_whatsapp` | Offline only | `client/presence.blood` |
| App-state keys, MACs, `LtHash`, indexes, processor, recovery, action builders, `server_sync` | Offline only | `sync/` |
| Binary XML node codec, typed `AttrParser`, v3 dictionary, secret-redacted formatter | Offline only | `stanza/` |
| Generated protobuf wire packages (63 packages, 340 enums, 1,192 messages) | Offline only | `wire/` |
| Device payload, session cache, disabled store, SQL query catalog & migrations v3–v16 | Offline only | `vault/` |
| Broadcast, business orders, keepalive, media retry, msg secrets, reporting tokens, `tctoken`/`cstoken`, push config, revision parser | Offline only | `client/` |
| Models, bot lookup table, event enums, and rich response blocks | Offline only | `model/` |
| AEAD, CBC, KDF, keypair helpers, `LogSink` effect, and secret redaction | Offline only | `kit/` |
| Newsletters (`w:mex`), call parse/reject, buttons/lists, `HistorySync` codecs | Offline only | `client/newsletter.blood`, `client/call.blood`, `codec/proto/wa_history_proto.blood` |
| VoIP media streams, passkey pairing, live full sync orchestration, binary GraphQL | Not implemented | - |

> [!WARNING]
> Modules marked `Offline only` pass unit, vector, and property tests locally, though they have not been exercised end-to-end against live WhatsApp servers from the library yet.

## Layout

<details>
<summary>Directory tree</summary>

```text
sangria/
├── model/                 # JID, records, events/, rich/ response blocks, bots, errors
├── crypto/                # std.crypto adapters, AES-256-CBC/CTR, XEdDSA
├── stanza/                # Binary node codec, AttrParser, dict/ v3, unpack, redacted XML
├── codec/proto/           # Compact hand-written message codecs used by runtime callers
├── wire/                  # 63 generated protobuf packages + armadilloutil
├── link/                  # FrameSocket, NoiseSocket, Noise XX handshake, cert check, FSM, backoff
├── signal/                # X3DH, Double Ratchet, Sender Keys, wire formats
├── vault/                 # MemoryStore, payload, cache, signal adapter, disabled, sql/ migrations v3-v16
├── sync/                  # lthash/, indexes, processor, recovery, actions, sync codecs
├── client/                # Runtime, pairing, directory, envelope, dispatch, media, groups, presence, broadcast, business, keepalive, mediaretry, msgsecret, reportingtoken, tctoken, cstoken, push, update, newsletter, call
├── kit/                   # AEAD, block cipher, KDF, keypair, LogSink effect, redaction
├── tests/                 # Golden vectors, verify.property, verify.Model checks
└── docs/                  # Feasibility audit and protocol notes
```

</details>

## Docs

- [docs/feasibility.md](docs/feasibility.md): Blood stdlib audit against WA MD requirements.
- [docs/protocol-notes.md](docs/protocol-notes.md): module mapping and protocol notes.
