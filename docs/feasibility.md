# Phase 0 Feasibility Audit: `sangria` in Blood

## Audit baseline

- **Blood repo:** `anomalyco/blood` at commit `b051dfc2569e742e5c394e4d4cb4f176774282b7` (latest release note in repo: `v0.0.30.md`).
- **Blood CLI on this machine:** Not installed yet (`~/.blood` does not exist). Installing via `https://blood-lang.org/install.sh` (or building from `_ref/blood`) is required before running `blood check` / `blood test`.
- **Host toolchain present:** `git 2.98.0`, `go 1.27.5 linux/amd64` (ready for generating differential golden vectors from `_ref/whatsmeow` and `_ref/libsignal`).
- **`whatsmeow` reference:** `tulir/whatsmeow` at commit `64f7de68a738bd9960b30bad8072fb460454f478` (`go 1.26.0`, toolchain `go1.27.5`).
- **`libsignal` reference:** `go.mau.fi/libsignal` (`tulir/libsignal-protocol-go`) at commit `03c2c1abfa7f522c1477f035fefb0e86b370075e`.

Note on naming trap: `_ref/blood/pkg/noise` is procedural Perlin/Simplex graphics noise, not the Noise Protocol Framework.

---

## Capability matrix: Blood vs WhatsApp Web MD needs

| Requirement | Status in Blood | Where it lives | Notes / gap |
|---|---|---|---|
| WebSocket client (`wss://`) | Available | `pkg/http/client/ws_client.blood` (`WsClient`, `WsConn`) | Pure-Blood RFC 6455 client. `WsConn.connect` accepts `extra_headers: [(str, str)]` (for `Origin`, `Cache-Control`, `Pragma`), supports binary frames, ping/pong, close, and separates sans-I/O `WsClient` from live `WsConn`. |
| TLS 1.3 | Available | `pkg/tls` + `pkg/tls/awslc` (`allow_ffi: true`) | `tls.awslc` wraps AWS-LC `v5.19.0-1` (prebuilt static archives, SHA-256 verified). **TLS 1.3 only**, no TLS 1.2 fallback. `tls.Unaudited` exists for pure-Blood tests only. |
| X25519 | Available (pure Blood only) | `std.crypto.x25519` | Exposes `x25519`, `x25519_public`, `x25519_shared`, `x25519_shared_into`. **Not exposed** by `pkg/crypto/awslc`. Unaudited. |
| Ed25519 | Available | `std.crypto.ed25519`, `pkg/crypto.ed25519` (`crypto.awslc`) | RFC 8032 signing, verification, and public key derivation. |
| XEdDSA (Curve25519 sign/verify) | **Missing** | None | Required for Signal signed pre-keys and WhatsApp Noise server certificate verification (`libsignal/ecc/SignCurve25519.go`). Must be implemented in `sangria` (pure Blood or tiny C shim). |
| AES-256-GCM | Available | `std.crypto.aes_gcm`, `pkg/crypto.aes_gcm` (`crypto.awslc`) | 96-bit nonce, 128-bit tag. Covers Noise XX handshake and transport frames. |
| AES-256-CBC + PKCS#7 | **Missing** | `std.crypto.aes` is `priv fn` only | Required for Signal Double Ratchet, Sender Keys, Pair Code ephemeral key encryption, and WhatsApp media encryption/decryption. `std.crypto.aes` has no public block encrypt/decrypt API. |
| HKDF-SHA256 | Available (pure Blood only) | `std.crypto.hkdf` | `hkdf_sha256_extract`, `hkdf_sha256_expand` (+ `_into`). Not exposed on `pkg/crypto.Crypto`. |
| HMAC-SHA256 / 384 / 512 | Available | `std.crypto.hmac`, `pkg/crypto.hmac` (`crypto.awslc`) | Covers Signal MAC, media HMAC-SHA256 truncated to 10 bytes, and WA cert checks. |
| SHA-256 / SHA-512 / MD5 | Available | `std.crypto.{sha256,sha512,md5}` | `md5` is needed for `waVersionHash` in `ClientPayload`. SHA-256 handles Noise mixing and media digests. |
| PBKDF2-HMAC-SHA256 | Available | `std.crypto.pbkdf2`, `pkg/crypto.pbkdf2` (`crypto.awslc`) | Needed for Pair Code key derivation. |
| CSPRNG | Available | `std.sys.Random` | Built-in host service. `crypto.awslc` also uses AWS-LC's OS-seeded DRBG internally. |
| `zlib` (RFC 1950) inflate/deflate | Available | `std.compress.deflate` | Exposes `inflate_zlib`, `inflate_zlib_into`, `deflate_zlib`, `deflate_zlib_into` with hard `max_out` bounds. Zero C FFI needed. |
| Protobuf wire codec | Available | `pkg/proto` | Wire reader/writer for varint, zigzag, fixed32/64, length-delimited, packed/unpacked repeated fields, groups, and unknown field preservation. |
| `.proto` code generator | Partial (`proto3` / `2024` only) | `apps/bproto` | **Gap:** WhatsApp `.proto` files (e.g. `WAWebProtobufsWa6.proto`) use `syntax = "proto2"`. `bproto` targets `proto3` and edition `2024`. |
| Concurrency / channels / timers | Available | `std.tasks`, `std.sync`, `std.time` | Scoped `fork`, `all`, `race`, `with_timeout`, `CancelSource`, `Channel<T>`/`Sink<T>`, `Mutex<T>`, `Atomic<T>`, `Shared<T>`, `WaitFlag`. |
| Deterministic async simulation | Available | `blood test --engine vm` + `std.tasks.Tasks.Deterministic` + `std.tasks.SimClock` | Runs virtual-time fibers inside the VM engine. Native runs execute deterministic forks inline. |
| Property testing & model checking | Available | `pkg/verify` | Built-in `property`, `compare` (differential shrinking), `ReachTracker`, `Model<S, A>` (`explore`, `liveness`, `conform`, `linearizable`). |
| SQLite / SQL driver | Available | `pkg/sql` + `pkg/bsqlite` | Pure-Blood SQLite 3 reader/writer with WAL and `:memory:` support. Zero C FFI needed for `SqlStore`. |
| Noise Protocol Framework | **Missing** | None | `pkg/noise` is graphics noise. `Noise_XX_25519_AESGCM_SHA256` must be written in `sangria/transport/noise`. |
| C FFI | Available | `extern service`, `ffi: Ffi { ... }` | Supported with `allow_ffi: true`, `Ffi.archives`, `c_sources`, and explicit `symbols` allowlists. |

---

## Architecture decisions for each gap

1. **Crypto backend (`crypto/` service boundary):**
   - Put a `sangria.crypto` service boundary over all primitives WhatsApp MD needs (`x25519`, `xeddsa_sign`, `xeddsa_verify`, `aes_256_gcm_seal/open`, `aes_256_cbc_encrypt/decrypt`, `hkdf_sha256`, `hmac_sha256`, `pbkdf2_sha256`, `sha256`, `sha512`, `md5`).
   - **v0.1 default (fastest path, zero extra C build):** Use `std.crypto` for `x25519`, `hkdf_sha256`, `sha256`, `sha512`, `md5`, `aes_gcm`, `hmac`, `pbkdf2` (or delegate `aes_gcm`/`hmac`/`pbkdf2` to `crypto.awslc` when `allow_ffi: true`), plus pure-Blood implementations of **AES-256-CBC + PKCS#7** and **XEdDSA** verified byte-for-byte against Go vectors from `_ref/libsignal` and `_ref/whatsmeow`.
   - **Fallback / hardening path:** Because `pkg/crypto.awslc` already ships the pinned `libanomaly_awslc_crypto` static archive, adding a tiny C shim later for `X25519`, `EVP_aes_256_cbc`, and `HKDF` requires no new native dependency downloads.

2. **WebSocket + TLS (`transport/ws`):**
   - Reuse `pkg/http/client` (`WsConn.connect` + `extra_headers`) directly behind a `sangria` transport service so tests can swap in a deterministic in-memory frame transport.
   - `tls.awslc` supports TLS 1.3 only. `web.whatsapp.com` negotiates TLS 1.3 normally; document this limit in case a corporate proxy forces TLS 1.2.

3. **Noise XX (`transport/noise`):**
   - Implement `Noise_XX_25519_AESGCM_SHA256` directly in Blood matching `_ref/whatsmeow/socket/noisehandshake.go` and `noisesocket.go` (3-byte big-endian length framing, `WAConnHeader` sent once on the first frame, big-endian `u32` counter at bytes `8..12` of the 12-byte IV, separate `read`/`write` keys and counters after handshake).

4. **zlib (`codec/binary`):**
   - Reuse `std.compress.deflate.inflate_zlib` with a hard `max_out` limit (matching `FrameMaxSize = 16 MiB` or lower configurable cap) so compressed bombs fail cleanly with typed errors instead of exhausting memory.

5. **Protobuf (`codec/proto`):**
   - Do not block on `apps/bproto` supporting `proto2`.
   - Reuse `pkg/proto` (`Writer`, `Reader`, `Options`, `UnknownFields`) directly for all wire encoding/decoding, and write minimal typed message structs for each phase (`HandshakeMessage`, `ClientPayload`, `CertChain`, `ADVSignedDeviceIdentity*`, `Message`, `MessageKey`, etc.). Preserve explicit presence with `Option<T>` where `proto2` distinguishes unset from default values.
   - If the schema surface grows past Phase 3, add a small script (Go or Blood) that parses the subset of `proto2` messages we use from `_ref/whatsmeow/proto` and emits `pkg/proto` codecs.

6. **SQLite persistence (`store/`):**
   - Reuse `pkg/sql` + `pkg/bsqlite` for `SqlStore`, with schema mirroring the core tables from `_ref/whatsmeow/store/sqlstore/upgrades/00-latest-schema.sql` (`device`, `identity_keys`, `pre_keys`, `sessions`, `sender_keys`, `app_state_*`, `contacts`, `chat_settings`, `lid_map`, `retry_buffer`).
   - Keep `MemoryStore` behind the same `Store` service for fast offline tests and `verify` models.

---

## Compiler & language constraints affecting design

From Blood's `docs/guide/{language,ownership,effects,concurrency,traps}.md`:

1. **No comments rule vs Blood syntax:** Blood supports `//` and `///` only (no `/* */`). Per `sangria` coding standards, source `.blood` files and scripts must contain no comments at all; documentation stays in `docs/`.
2. **No cyclic reference graphs & no `dyn`:** Blood has no `dyn` traits, no GC, and no lifetime annotations. Pending IQ waiters, event subscribers, and Signal sessions should use ID/key-indexed tables (`Map<str, ...>` or `std.SlotMap`) instead of object graphs with back-pointers.
3. **No imports & dot paths:** Everything outside `@prelude` uses full dot paths (`std.crypto.sha256`, `proto.Writer.new`).
4. **No `as` casts & explicit numeric suffixes:** Write `x.to_u64()` and `5u64`. Checked arithmetic traps on overflow (`integer_overflow`); use `@overflow(wrap)` only on intentional wrapping bit-math (e.g. `LtHash` 16-bit addition, crypto rotations).
5. **No UTF-8 slicing on untrusted bytes:** `s[a..b]` traps on non-UTF-8 boundaries. Collect network text into `std.bytes.Bytes` and validate with `to_str()?`.
6. **Pre-alpha & unaudited warnings:** Blood explicitly warns that `std.crypto`, `pkg/crypto`, `pkg/tls`, and the `crypto.awslc`/`tls.awslc` bindings are pre-alpha and unaudited, and breaking changes will occur before 1.0.
7. **Traits cannot declare `needs`:** Capability-bearing operations (network, clock, RNG, store, logger) must be declared as `service`s, not `trait`s. `provide` stacks layers at roots (`main` and tests).
8. **Linear types & `defer`:** `WsConn`, `Channel<T>`, `Sink<T>`, `Shared<T>`, and `Task<T, E>` are `linear` and must be consumed on every path. Runtime traps skip `defer`, so secret zeroing on trap is best-effort.
9. **Concurrency caveat on VM vs native:** `std.tasks.Tasks.Deterministic` + `SimClock` only run true virtual-time fibers under `blood test --engine vm`. Native execution runs deterministic forks inline, so tests relying on virtual-time ordering (`race` between sleeps) must target `--engine vm`.
10. **Second-class closures & `fails`:** Stored `fn(...)` values cannot capture or declare `needs`/`fails`. Event handlers and IQ waiters should use channels/tables or direct inline callbacks.
11. **Zero-copy `view` rules:** Keep `buf`/`Vec` ownership clean; use `get_view`/`view_of` for reads and `std.Vec.take`/`replace` instead of moving out of indexed slots.

---

## Answers to PRD open questions (Section 7)

1. **Stdlib vs C FFI:**
   - Pure Blood already covers WebSocket framing/client (`pkg/http/client`), protobuf wire codec (`pkg/proto`), `zlib` (`std.compress.deflate`), SQLite (`pkg/bsqlite`), SHA-256/512/MD5, HKDF-SHA256, HMAC-SHA256, PBKDF2-SHA256, X25519, Ed25519, and AES-256-GCM.
   - `pkg/tls/awslc` and `pkg/crypto/awslc` provide prebuilt AWS-LC C bindings (`allow_ffi: true`) for TLS 1.3 and audited HMAC/PBKDF2/Ed25519/AES-GCM.
   - Only **AES-256-CBC + PKCS#7**, **XEdDSA**, and **Noise XX** are missing from both Blood stdlib and `pkg/crypto/awslc` and must be written in `sangria` (pure Blood first, with optional C shim into the already-pinned `libanomaly_awslc_crypto` archive later).
2. **Concurrency model for read loop + keepalive + IQ waiters:**
   - Use a structured `scope` with `fork` tasks communicating over `std.sync.Channel<T>`/`Sink<T>` and `CancelSource`: a WebSocket read task pushes decoded binary nodes into an inbound channel (or dispatches directly to a mutex-guarded IQ waiter table mapping `id -> Sink<Node>`), a keepalive task loops with `with_timeout`/`std.tasks.sleep`, and a writer task or `Mutex`-guarded `WsConn` serializes outbound frames with monotonic write nonce counters.
3. **Deterministic I/O mock simulation in `blood test` + `verify`:**
   - Yes. Explicit service effects (`Net`, `Clock`, `Rng`, `Store`, `Logger`) let tests substitute in-memory layers inside `provide { ... }`. Running `blood test --engine vm` executes `std.tasks.Tasks.Deterministic` and `SimClock` on fibers with deterministic virtual time, and `pkg/verify` adds tape shrinking, `compare` differential tests, and `Model<S, A>` exhaustive state exploration.
4. **Maintaining `codec/proto` against `_ref/whatsmeow/proto`:**
   - Start with hand-written minimal structs on top of `pkg/proto` (since `apps/bproto` only handles `proto3` / `2024`, whereas WA uses `proto2`). Keep field numbers and wire types matched directly to `_ref/whatsmeow/proto/*/*.proto` and validate every message against Go marshal/unmarshal golden vectors. Add a small codegen script only if the number of required messages outgrows hand maintenance after Phase 3.

---

## Immediate next step before Phase 1 coding

Install the Blood toolchain (`curl -fsSL https://blood-lang.org/install.sh | sh` and verify `blood --version`), confirm whether to pin the installed release tag or build from `_ref/blood` commit `b051dfc2569e742e5c394e4d4cb4f176774282b7`, then initialize `workspace.blood` / `package.blood` and begin Phase 1 (`types/`, `crypto/`, `codec/binary/`, `codec/proto/`).
