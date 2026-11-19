# Buzz Controller

Turn smartphones into **Buzz! controllers** for **PCSX2** and **RPCS3**.

A small Python server runs on the same machine as your emulator, exposes a local API,
and simulates keyboard presses with `pyautogui`. Players open a web page on their phone,
enter the host's session code or URL, pick a player number, and start buzzing.

## Features

- Supports **1–7 players**
- Works over the **local network** or the **internet** (via a Cloudflare tunnel)
- Simple web client — no app install on phones
- Optional desktop **GUI** showing session code, URL, and live logs
- CLI mode for headless use
- Prebuilt app scripts for macOS and Windows

## How it works

```
Player's phone (index.html + controller.html)
        │  button press
        ▼
Cloudflare tunnel  ──►  Flask server (port 5001)
        │                     │
        │                     ▼
        │              pyautogui.keyDown/keyUp
        ▼                     │
  PCSX2 / RPCS3  ◄────────────┘
```

1. The host runs `buzz_controller.py`. A local Flask server starts on port `5001`.
2. If `cloudflared` is available, a public `https://<name>.trycloudflare.com` URL is created.
3. Players open the web client, enter the session code/URL, and choose a player.
4. Each button press is sent to `/api/press`, which sends the mapped key to the emulator.

## Requirements

- Python 3.8+ (with Tkinter for GUI mode; included in most installers)
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/)
  for remote play (optional for local-only mode)
- macOS: grant **Accessibility** permission to Terminal (or the built app) so key
  presses can be simulated
- PCSX2/RPCS3 configured with matching key bindings (see below)

## Quick start (from source)

```bash
git clone https://github.com/jv36/buzz_controller.git
cd buzz_controller

python3 -m venv env
source env/bin/activate          # Windows: env\Scripts\activate
pip install -r requirements.txt

python buzz_controller.py
```

The GUI opens and shows a **session code** and **server URL** once the tunnel is ready.

### Command-line options

| Command | Description |
| --- | --- |
| `python buzz_controller.py` | GUI mode + Cloudflare tunnel (default) |
| `python buzz_controller.py --cli` | Terminal-only mode + Cloudflare tunnel |
| `python buzz_controller.py --local` | Local network only, no tunnel |

On macOS you may need to point `python` at Homebrew's Python first:

```bash
export PATH="$(brew --prefix python)/libexec/bin:$PATH"
```

## Hosting the web client

The client is plain HTML (`index.html` and `controller.html`) and can be hosted anywhere.

**Local (same Wi-Fi):**

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` on the host, or `http://<host-ip>:8000` on phones.
Find your IP with `ipconfig getifaddr en0` (macOS) or `ipconfig` (Windows).

**Public (recommended for remote players):**

- **GitHub Pages** — upload `index.html` and `controller.html`, enable Pages
- **Netlify / Vercel** — drag and drop the two files
- Any static host

Players open the client URL, paste the session code or full tunnel URL, and join.

## Key mappings

Configure these bindings in PCSX2/RPCS3. Edit `KEY_MAPPING` in `buzz_controller.py`
to change them.

| Player | Buzz (big) | Blue | Orange | Green | Yellow |
| --- | --- | --- | --- | --- | --- |
| 1 | `1` | `q` | `w` | `e` | `r` |
| 2 | `2` | `a` | `s` | `d` | `f` |
| 3 | `3` | `z` | `x` | `c` | `v` |
| 4 | `4` | `u` | `i` | `o` | `p` |
| 5 | `5` | `t` | `y` | `g` | `h` |
| 6 | `6` | `b` | `n` | `j` | `k` |
| 7 | `7` | `l` | `m` | `,` | `.` |

## Building a standalone app

The build scripts bundle Python and `cloudflared` into a single executable.

**macOS:**

```bash
chmod +x build_mac.sh
./build_mac.sh
```

**Windows:**

```cmd
build_windows.bat
```

Output is written to `dist/`. On first launch, the OS may warn about an unsigned
app — allow it in **System Settings → Privacy & Security** (macOS) or **Windows
Defender** (Windows).

See [BUILD.md](BUILD.md) for details and manual PyInstaller commands.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Server status page |
| `GET` | `/api/ping` | Health check, returns session code |
| `GET` | `/api/info` | Session code, public URL, player list |
| `POST` | `/api/press` | Send a button press `{ "player": 1, "button": "blue" }` |

Valid buttons: `big`, `blue`, `orange`, `green`, `yellow`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Buttons do nothing | Grant Accessibility permission (macOS) and check key bindings in the emulator |
| `cloudflared not found` | Install it, or run with `--local` |
| Players can't connect | Verify the tunnel URL in a browser; check the session code |
| CORS / connection errors | Host the client over HTTPS, and make sure the tunnel uses HTTPS |
| GUI does not start | Tkinter may be missing; run with `--cli` |
| Tunnel URL changes every launch | This is normal for Cloudflare quick tunnels |

## Security notes

- Anyone with the session code/URL can send button presses. Share it only with players.
- Quick tunnels get a new random URL on every launch.
- The server binds to `0.0.0.0:5001`; on untrusted networks, use a firewall.

## License

Licensed under [CC BY-NC-SA 4.0](LICENSE).

## Credits

Built with Flask, pyautogui, and Cloudflare Tunnel.
