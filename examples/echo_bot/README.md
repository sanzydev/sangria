# echo_bot

Minimal WhatsApp Web Multi-Device bot built on `sangria`.

## Layout

| File | Responsibility |
| --- | --- |
| `main.blood` | CLI parsing (`qr`, `pair <phone>`, `--db`, `--verbose`, `--help`) and command router (`handle_bot_command`) |
| `session.blood` | Noise XX handshake, reconnect loop (`515`), keepalive, `usync` device fan-out, prekey fetch, and retry handling |
| `pairing.blood` | QR link rendering and pair-code (`companion_hello` / `companion_finish`) flow |
| `crypto_io.blood` | CSPRNG helpers, device key generation, and prekey batch creation |
| `sql_store.blood` | SQLite session, prekey, identity, LID map, sender key, and retry buffer persistence |
| `live_ws.blood` | TLS WebSocket transport adapter |
| `qr.blood` | Pure-Blood ISO 18004 terminal QR renderer |
| `sample.png` | 512×512 PNG test image used by `.img` |
| `logger.blood` | Timestamped ANSI console logger and stanza formatter |

## Build

From the repository root:

```sh
blood build echo_bot.main -o sangria_bot
```

## Run

Pair via terminal QR (default when no session exists in `sangria.db`):

```sh
./sangria_bot
```

Pair via 8-character pair code (international format, digits or `+` accepted):

```sh
./sangria_bot pair 6280000000000
```

Options:

- `--db <path>`: path to the SQLite session database (default `sangria.db`).
- `--verbose` / `-v`: print raw routine stanzas (`ib`, `ack`, `notification`, `chatstate`).
- `--help` / `-h`: show usage and exit.

Once paired, run `./sangria_bot` again to resume the stored session.

## Built-in commands

- `menu`, `.menu`, `!menu`, `help`, `.help`, `!help`: shows the bot menu.
- `ping`, `.ping`, `!ping`: replies `pong`.
- `echo <text>`, `.echo <text>`, `!echo <text>`: replies `<text>`.
- `img`, `.img`, `!img`, `image`, `.image`, `!image`: uploads and sends `examples/echo_bot/sample.png`.

## Example output

```text
sangria_bot  |  6280000000000:1@s.whatsapp.net  |  sangria.db
12:00:01 INFO  connecting wss://web.whatsapp.com/ws/chat
12:00:02 OK    connected
12:00:03 IN    <peer_id>  .ping
12:00:03 OUT   <peer_id>  pong  (2 dev, pkmsg, 3EB00000)
```

Test only with a sandbox number. Third-party WhatsApp clients violate WhatsApp terms and may be suspended. Blood and `sangria` crypto/TLS are pre-alpha and unaudited.
