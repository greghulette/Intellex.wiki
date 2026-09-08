# Installing

Intellex is a single self‑contained program. There is no Python to install, no Node, and no runtime to keep current — everything it needs is inside it.

---

## Windows

Run **`Intellex.exe`**. That is the whole install.

To make it behave like a proper installed program — searchable in the Start Menu, and pinnable — run this once from the repo:

```
powershell -ExecutionPolicy Bypass -File scripts\install-windows.ps1
```

That copies the executable to `%LOCALAPPDATA%\Programs\Intellex` and creates a Start Menu shortcut.

> **Pinning to the taskbar is one manual step.** Windows 10 and 11 deliberately block a program from pinning itself, and every workaround still circulating either stopped working or trips Defender. Find Intellex in the Start Menu, right‑click, **Pin to taskbar**. Once.

**SmartScreen** may warn the first time. The build is unsigned, which is normal for a small tool like this — choose **More info → Run anyway**.

---

## macOS

Open the `.dmg` and drag **Intellex** to Applications, the usual way.

The first launch needs one extra step because the app is unsigned: **right‑click the app → Open**, then confirm. Double‑clicking a quarantined app only offers "Move to Bin"; the right‑click path is what gives you the **Open** button.

---

## Where it keeps things

Your settings, the updated tool bundles and the offline firmware cache live outside the app, so an app update never disturbs them:

| Platform | Location |
|---|---|
| Windows | `%LOCALAPPDATA%\Intellex` |
| macOS | `~/Library/Application Support/Intellex` |

This is also the recovery lever. The copies of the tools that **shipped inside** the app are never modified, so if an update ever leaves a tool broken, delete the matching folder here and Intellex falls straight back to what it shipped with. See [[Updating and Offline Use]].

---

## Running from source

Only needed if you are working on Intellex itself.

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
python tools/fetch_webui.py --tool all      # fetch both browser tools
python src/app.py
```

Building a standalone executable:

| Platform | Command | Produces |
|---|---|---|
| Windows | `scripts\build-windows.bat` | `dist\Intellex.exe` |
| macOS | `scripts/build-macos.command` | `dist/Intellex.app` and a `.dmg` |

Both scripts fetch the two browser tools and the firmware cache **before** building, so the result works offline out of the box.

---

## Command line

Intellex is a windowed app and needs no arguments, but a few are useful:

| Flag | What it does |
|---|---|
| `--serial COM5` | Attach that port at launch and skip the chooser |
| `--ws 192.168.4.1` | Attach that droid at launch and skip the chooser |
| `--browser` | Serve only; open the tool in your normal browser instead of an app window |
| `--port 8765` | Serve on a different local port |
| `--no-auto-bounce` | Never touch the WiFi adapter (see [[Troubleshooting]]) |
