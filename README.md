# sangria

Experimental WhatsApp Web Multi-Device client library written in [Blood](https://blood-lang.org) (`0.0.30`).

> WhatsApp does not permit third-party clients, so accounts used with this library can be restricted or suspended. Test only with sandbox numbers and low message rates.
>
> Blood is pre-alpha (tested at commit `b051dfc2569e742e5c394e4d4cb4f176774282b7`). Cryptography in `crypto/` and `std.crypto` and TLS handling are unaudited. Do not use this in production.

## Overview

`sangria` implements the WhatsApp Web Multi-Device protocol directly in Blood, without a garbage collector or headless browser. Network, clock, RNG, storage, and logging sit behind explicit Blood service effects so codecs, protocol state machines, and crypto stay testable offline.

### What works

- `codec/binary/`: binary node encoder/decoder with the v3 single-byte (236) and double-byte (4 × 256) token dictionaries, nibble/hex packing, and RFC 1950 `zlib`.
- `codec/proto/`: `proto2`-compatible codecs built on `pkg/proto` (`HandshakeMessage`, `CertChain`, `ClientPayload`, `AdvSignedDeviceIdentity`, `DeviceProps`, `MessageKey`, `ExtendedTextMessage`, `ProtocolMessage`, `DeviceSentMessage`, `ReactionMessage`, `SenderKeyDistributionMessage`, `WaMessage`).
- `transport/noise/` and `transport/ws/`: `Noise_XX_25519_AESGCM_SHA256`, 3-byte big-endian framing, `FrameDecoder`, `NoiseCipher`, server certificate chain verification with validity window checks, connection FSM, and backoff policy.
- `crypto/`: `std.crypto` adapters (SHA-256/512, MD5, HMAC, HKDF, PBKDF2, X25519, AES-256-GCM), plus pure-Blood AES-256-CBC/CTR with PKCS#7 and XEdDSA sign/verify.
- `signal/`: X3DH, 1:1 Double Ratchet with serialized skipped message keys, wire formats for `pkmsg`/`msg`/`skmsg`/`skdm`, and group Sender Keys.
- `appstate/`: `LtHash` (`"WhatsApp Patch Integrity"`, 128-byte wrapping little-endian `u16`).
- `store/`: in-memory store and `SQL_SCHEMA_V1` for device keys, prekeys, sessions, identities, sender keys, LID mappings, and retry buffer.
- `client/`:
  - `client.blood`: `IqCorrelator`, pair-code encoding, login payload builder, and media HKDF/AES-256-CBC/HMAC-10 helpers.
  - `pair.blood`: QR payload formatting, registration payload with `DeviceProps`, ADV account signature verification, device signing, and `pair-success` handling.
  - `directory.blood`: `usync` device/LID queries and parsers (including hosted devices), participant list hash (`2:...`), prekey upload/fetch IQ builders, and `PreKeyBundle` parsing.
  - `envelope.blood`: `3EB0` message ID generation, message classification, `DeviceSentMessage` pairing, DM/group/peer stanza builders, and reaction/revoke/edit builders.
  - `media.blood`: `media_conn` IQ builder/parser, media upload encryption and URL formatting, upload response JSON parsing, PNG dimension reading, and `ImageMessage` builder.
  - `dispatch.blood`: stanza source parser (PN/LID/hosted/group/from-me/recipient), `<ack>` and delivery receipt builders, retry receipt builder with optional `<keys>` and `<device-identity>`, retry receipt parser and resend stanza builder, `RetryCache` ring buffer, and `encrypt` notification parser.

Not implemented yet: VoIP/calls, full app-state snapshot/patch sync, media download over HTTP, newsletters, and full group administration.

## Layout

```text
sangria/
├── types/                 # JID, AD-JID, LID, DeviceRecord, Event, typed errors
├── crypto/                # std.crypto adapters, AES-256-CBC/CTR, XEdDSA
├── codec/
│   ├── binary/            # Binary node codec, token dictionary, zlib framing
│   └── proto/             # Handshake, ADV, DeviceProps, and message codecs
├── transport/
│   ├── noise/             # Noise XX handshake, framing, cert verification
│   └── ws/                # Connection FSM, reconnect policy, FrameTransport service
├── signal/                # X3DH, Double Ratchet, Sender Keys, wire formats
├── store/                 # MemoryStore and SQL_SCHEMA_V1
├── appstate/              # LtHash
├── client/                # Pairing, directory (usync/prekeys), envelope, dispatch, media
├── examples/
│   └── echo_bot/          # Modular echo bot with QR and pair-code login
├── tests/                 # Golden vectors, verify.property, verify.Model checks
└── docs/                  # Feasibility audit and protocol notes
```

## Requirements

- Blood compiler `0.0.30` with `sql`, `sql.sqlite`, `http`, `tls`, `tls.awslc`, `proto`, and `verify`.
- Linux (`linux/amd64` tested).

## Build and test

```sh
blood check
blood test
blood build echo_bot.main -o sangria_bot
```

`blood test` runs 27 offline tests: codec, crypto, Noise, Signal, `usync`, retry, envelope, and media vectors, 4 `verify.property` tests, and 2 `verify.Model` state-machine checks. All 27 pass.

## Quick start

Full options and file breakdown are in [examples/echo_bot/README.md](examples/echo_bot/README.md).

```sh
# Pair with a terminal QR code, or resume sangria.db
./sangria_bot

# Pair with an 8-character code (international format)
./sangria_bot pair 6280000000000

# Custom SQLite path and raw stanza logging
./sangria_bot --db session.db --verbose

# Show CLI flags
./sangria_bot --help
```

Built-in bot commands are `menu` / `.menu` / `!menu`, `ping` / `.ping` / `!ping`, `echo <text>`, and `img` / `.img` / `!img`.

## Docs

- [docs/feasibility.md](docs/feasibility.md): Blood stdlib audit against WA MD requirements.
- [docs/protocol-notes.md](docs/protocol-notes.md): mapping from protocol components to `sangria` modules.
- [examples/echo_bot/README.md](examples/echo_bot/README.md): echo bot usage and layout.
