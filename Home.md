# Intellex Wiki

**Intellex** — the desktop companion for NaviCore and WCB. It talks to a droid over a **USB cable** or over **WiFi**, and hosts the config tools you already know: the NaviCore config tool and the WCB Wizard, both in one window, both on the same link.

Named for the Intellex, the droid brain Industrial Automaton fits to an R2‑series astromech.

---

## Why it exists

The browser tools are good, and Intellex does not replace them — it **hosts the same tools, unmodified**, and gives them three things a browser cannot:

| | In a browser | In Intellex |
|---|---|---|
| **Opening a serial port** | Chrome asserts DTR/RTS inside `open()`, and there is no way to stop it — **the droid reboots on every page refresh** | Opens the port without touching the control lines. No reboot. |
| **Talking over WiFi** | A page served from `https://…github.io` cannot open `ws://` to a board (mixed content) | The page and the socket share one local origin, so WiFi is just another cable |
| **Working with no internet** | The tool has to be fetched | Tools, firmware *and* the wikis are kept on disk |

That first row is the reason this exists. It is not a preference — no browser‑side work can fix it.

---

## Quick start

1. **[Download the latest Intellex](https://github.com/greghulette/Intellex/releases/latest)** and install it → [[Installing]]
2. **Plug in a cable, or join the droid's WiFi** → [[Connecting]]
3. **Pick your droid** in the launcher, choose a layout, press **Connect and open** → [[Using the Tools]]

Before a con, open **Settings** and press **Update tools**, **Download firmware** and **Download docs** once while you still have a network → [[Updating and Offline Use]]. Intellex tells you itself when a newer version of the app is out.

---

## Documentation

| Page | What's in it |
|---|---|
| [[Installing]] | The download, Windows and macOS, updating the app, running from source |
| [[Connecting]] | The launcher, USB vs WiFi, droids, WCBs and relays, unlocking a droid with its access token |
| [[Using the Tools]] | One window or two, side by side, switching the link |
| [[Flashing]] | Flashing a NaviCore or a WCB, and choosing a firmware branch |
| [[Updating and Offline Use]] | Keeping the tools current, and working with no network at all |
| [[Troubleshooting]] | It cannot see my droid, a locked droid, the board rebooted, the window is off screen |

For the droid and board themselves, the existing wikis are still the reference — this one only covers the desktop app:

- **NaviCore** — controller setup, actions, wiring, config tool
- **WCB** — boards, mesh, ESP‑NOW, the Wizard

---

## How it works (one paragraph)

Intellex runs a small web server on your own machine at `http://127.0.0.1:8765`. It serves the NaviCore config tool at `/` and the WCB Wizard at `/wcb/Wizard/`, and it opens one WebSocket back to itself. Whatever you picked in the launcher — a COM port or a droid's WiFi address — is attached to the far end of that socket. The page never knows the difference, which is exactly the point: **the tools are not forked**, they are the same files published on GitHub Pages, so a fix to the web tool is a fix here too.
