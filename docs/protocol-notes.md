# Protocol Notes: `_ref/whatsmeow` & `_ref/libsignal` -> `sangria`

Reference commits:
- `whatsmeow`: `64f7de68a738bd9960b30bad8072fb460454f478`
- `libsignal`: `03c2c1abfa7f522c1477f035fefb0e86b370075e`

---

## Module mapping

| Reference source | `sangria` module | Scope |
|---|---|---|
| `_ref/whatsmeow/types/jid.go`, `types/message.go`, `types/group.go`, `types/events/events.go` | `types/` | `Jid` (user, raw agent, device, server, integrator), AD-JID, LID, `Device`, `Event` enum, typed error enums. |
| `_ref/whatsmeow/util/gcmutil`, `_ref/whatsmeow/util/hkdfutil`, `_ref/libsignal/ecc/SignCurve25519.go`, `_ref/libsignal/kdf/HKDF.go`, `_ref/libsignal/cipher/Cbc.go` | `crypto/` | Effect boundary + adapters for X25519, Ed25519, XEdDSA, AES-256-GCM, AES-256-CBC (+ PKCS#7), HKDF-SHA256, HMAC-SHA256, PBKDF2-SHA256, SHA-256, SHA-512, MD5. |
| `_ref/whatsmeow/binary/{node,attrs,encoder,decoder,unpack,errors}.go`, `binary/token/token.go` | `codec/binary/` | Binary XMPP-like node AST, single-byte & double-byte dictionaries (`DictVersion = 3`), nibble/hex packing, zlib unpack (`std.compress.deflate.inflate_zlib`). |
| `_ref/whatsmeow/proto/wa*/` | `codec/proto/` | Hand-written `proto2`-compatible codecs built on Blood's `pkg/proto` wire reader/writer. |
| `_ref/whatsmeow/socket/{constants,noisehandshake,noisesocket}.go`, `handshake.go` | `transport/noise/` | 3-byte big-endian length framing, `Noise_XX_25519_AESGCM_SHA256`, WA cert chain verification, split `read`/`write` AEAD cipher states. |
| `_ref/whatsmeow/socket/framesocket.go`, `socket/dialopts.go` | `transport/ws/` | WebSocket transport over Blood `pkg/http/client` (`WsConn`) behind a `Transport` service effect, with reconnect backoff + jitter. |
| `_ref/libsignal/{ecc,ratchet,session,groups,protocol,serialize}` | `signal/` | X3DH session setup, Double Ratchet (with skipped message keys), Sender Keys for groups, pre-key replenishment. |
| `_ref/whatsmeow/store/{store,signal,clientpayload,sessioncache}.go`, `store/sqlstore/upgrades/00-latest-schema.sql` | `store/` | `Store` service contract, `MemoryStore`, `SqlStore` via Blood `pkg/sql` + `pkg/bsqlite`. |
| `_ref/whatsmeow/appstate/{decode,encode,hash,keys,recovery}.go`, `appstate/lthash/lthash.go` | `appstate/` | Phase 4: `LtHash` (`"WhatsApp Patch Integrity"`, 128-byte output), snapshot/patch sync & MAC checks. |
| `_ref/whatsmeow/{client,pair,pair-code,send,message,retry,receipt,keepalive,prekeys,upload,download,group}.go` | `client/` | Pairing (QR & 8-char Pair Code), IQ tag correlator, keepalive, send/recv, retry receipts, media upload/download, groups. |

---

## Key wire constants & formats

### Transport & Noise (`socket/constants.go`, `noisehandshake.go`, `noisesocket.go`, `handshake.go`)
- **WebSocket URL:** `wss://web.whatsapp.com/ws/chat`
- **HTTP headers:** `Origin: https://web.whatsapp.com`, `Cache-Control: no-cache`, `Pragma: no-cache`
- **Noise pattern:** `"Noise_XX_25519_AESGCM_SHA256\0\0\0\0"` (32 bytes, copied directly into initial `hash` and `salt` without hashing)
- **Connection header:** `['W', 'A', 6, 3]` (`WAMagicValue = 6`, `token.DictVersion = 3`). Sent once as a prefix on the very first outgoing frame.
- **Frame length prefix:** 3-byte big-endian unsigned integer; `FrameMaxSize = 1 << 24` (16,777,216 bytes).
- **AEAD IV:** 12 bytes, zeros in `0..8`, big-endian `u32` monotonic counter in `8..12`. Counter resets to `0` on `MixIntoKey`.
- **Key mixing:** `HKDF-SHA256(ikm = data, salt = nh.salt, info = empty) -> 64 bytes`: first 32 bytes become new `salt`, next 32 bytes become new AES-256-GCM `key`.
- **Final split (`Finish`):** `HKDF-SHA256(ikm = empty, salt = nh.salt, info = empty) -> 64 bytes`: first 32 bytes are `write_key`, next 32 bytes are `read_key`.
- **WA root cert issuer:** `WACertIssuerSerial = 0`
- **WA root cert public key (`WACertPubKey`, 32 bytes):**
  `14 23 75 57 4d 0a 58 71 66 aa e7 1e be 51 64 37 c4 a2 8b 73 e3 69 5c 6c e1 f7 f9 54 5d a8 ee 6b`
- **Handshake response timeout:** 20 seconds.
- **Handshake sequence:**
  1. Start with pattern + `Authenticate(WAConnHeader)` + `Authenticate(ephemeral_pub)`.
  2. Send `HandshakeMessage { client_hello: { ephemeral } }`.
  3. Receive `HandshakeMessage { server_hello: { ephemeral, static, payload } }`.
  4. `Authenticate(server_ephemeral)`, `MixDH(client_eph, server_eph)`, decrypt `server_static` (expect 32 bytes), `MixDH(client_eph, server_static)`, decrypt `payload` (`CertChain`), verify certificate chain against `WACertPubKey` and `server_static`.
  5. Encrypt client noise static pubkey, `MixDH(client_static, server_ephemeral)`, encrypt `ClientPayload` protobuf, send `HandshakeMessage { client_finish: { static, payload } }`.
  6. Call `Finish` to split `write_key` / `read_key`.

### Client version (`store/clientpayload.go`)
- **`waVersion`:** `[2, 3000, 1060380832]`
- **`waVersionHash`:** `MD5("2.3000.1060380832")` (16 bytes).
- Keep version constants isolated in one file so updates stay mechanical.

### Binary node codec (`binary/token/token.go`, `binary/unpack.go`)
- **`DictVersion`:** `3`
- **Tags:**
  - `ListEmpty = 0`
  - `Dictionary0..3 = 236..239`
  - `InteropJID = 245`, `FBJID = 246`, `ADJID = 247`
  - `List8 = 248`, `List16 = 249`
  - `JIDPair = 250`
  - `Hex8 = 251`, `Nibble8 = 255` (`PackedMax = 127`)
  - `Binary8 = 252`, `Binary20 = 253`, `Binary32 = 254`
- **Unpack flag:** First byte of decrypted frame is `data_type`. If `(data_type & 2) != 0`, inflate remaining bytes with RFC 1950 `zlib`. Otherwise strip the leading byte and decode directly. Outgoing frames prepend `0x00` (uncompressed).

### Pairing (`pair.go`, `pair-code.go`)
- **Pair code alphabet:** Base32 `"123456789ABCDEFGHJKLMNPQRSTVWXYZ"` over 5 random bytes (8 characters).
- **Companion ephemeral key bundle:** 32-byte salt, 16-byte IV, X25519 ephemeral keypair.
- **QR login:** Uses `DeviceProps.PlatformType` and emits pairing ref + key info to the application via `Event.QR`.

### Signal & XEdDSA (`_ref/libsignal`)
- `ecc/SignCurve25519.go`: XEdDSA signing derives the Edwards public point `A` from the clamped X25519 private scalar, computes `r = SHA-512(0xFE || 31x0xFF || priv || msg || random64)`, `R = rB`, `h = SHA-512(R || A || msg)`, `s = r + h * priv (mod L)`, and stores the sign bit of `A` in the high bit of `s[63]`.
- `kdf/HKDF.go`: Standard RFC 5869 HKDF-SHA256.
- `cipher/Cbc.go`: AES-256-CBC with PKCS#7 padding.
- `ratchet/`, `session/`, `groups/`: Standard Signal v3 Double Ratchet and Sender Key state machines.

### Media (`upload.go`, `download.go`)
- **Streaming sidecar chunk size:** `65536` bytes (`64 * 1024`).
- **Media HMAC length:** `10` bytes (truncated HMAC-SHA256).
- Encryption uses HKDF-SHA256 key expansion into IV (16 B), cipher key (32 B AES-256-CBC), MAC key (32 B HMAC-SHA256), and ref key.

### SQLite schema (`store/sqlstore/upgrades/00-latest-schema.sql`)
Core tables for P0/P1:
- `device` (jid, lid, registration_id, noise_key, identity_key, signed_pre_key*, adv_*, platform, business_name, push_name, lid_migration_ts, companion_meta_nonce)
- `identity_keys` (our_jid, their_id, identity)
- `pre_keys` (jid, key_id, key, uploaded)
- `sessions` (our_jid, their_id, session)
- `sender_keys` (our_jid, chat_id, sender_id, sender_key)
- `lid_map` (lid, pn)
- `contacts`, `chat_settings`, `retry_buffer`, `event_buffer`, `privacy_tokens`, `nct_salt`
- Phase 4 app state: `app_state_sync_keys`, `app_state_version` (128-byte LtHash), `app_state_mutation_macs`

### Minimum `.proto` files per phase
- **P0 (`waWa6`, `waCert`, `waAdv`, `waE2E`, `waCommon`):**
  - `WAWebProtobufsWa6.proto` (`HandshakeMessage`, `ClientPayload`, `UserAgent`, `AppVersion`, `DevicePairingData`)
  - `WAWebProtobufsCert.proto` (`CertChain`, `NoiseCertificate`)
  - `WAAdv.proto` (`ADVSignedDeviceIdentity`, `ADVDeviceIdentity`, `ADVSignedDeviceIdentityHMAC`)
  - `WAWebProtobufsE2E.proto` (subset: `Message`, `ExtendedTextMessage`, `ContextInfo`, `ProtocolMessage`)
  - `WACommon.proto` (`MessageKey`)
- **P1/P2 (`waMediaTransport`, `waSyncAction`, `waHistorySync`):** Added incrementally when media, app state sync, and history sync land.
