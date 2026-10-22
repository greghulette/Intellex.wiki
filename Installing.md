# Installing

## Download

**[Download the latest Intellex](https://github.com/greghulette/Intellex/releases/latest)** — the newest release, with a file for each computer under **Assets**:

| Your computer | File |
|---|---|
| Windows 10 / 11 | `Intellex-<version>-windows.exe` |
| Mac with an Intel processor | `Intellex-<version>-macos-x86_64.dmg` |
| Mac with Apple silicon (M1 and later) | `Intellex-<version>-macos-arm64.dmg` |

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" is Apple silicon, "Processor: … Intel" is Intel.

The `.zip` files and `SHA256SUMS.txt` beside them are what Intellex's own **Update Intellex** button downloads and checks — you do not need them.

Intellex is a single self‑contained program. There is no Python to install, no Node, and no runtime to keep current — everything it needs is inside it, including the two config tools, the three wikis and the firmware for flashing with no internet, all as they were when the release was built.

---

## Windows

Download `Intellex-<version>-windows.exe` and run it. That is the whole install.

To make it behave like a proper installed program — searchable in the Start Menu, and pinnable — put it somewhere permanent first, for example `%LOCALAPPDATA%\Programs\Intellex\Intellex.exe`, and make a Start Menu shortcut to it.

> **Pinning to the taskbar is one manual step.** Windows 10 and 11 deliberately block a program from pinning itself. Find Intellex in the Start Menu, right‑click, **Pin to taskbar**. Once.

**SmartScreen** warns the first time, because the program is not code‑signed. Choose **More info → Run anyway**. Updates installed by Intellex itself do not ask again.

---

## macOS

Open the `.dmg` and drag **Intellex** to Applications, the usual way.

The first launch needs one extra step because the app is not signed: **right‑click the app → Open**, then confirm. Double‑clicking a quarantined app only offers "Move to Bin"; the right‑click path is what gives you the **Open** button.

The first time it looks for droids, macOS asks **"Allow Intellex to find devices on local networks?"** — choose **Allow**, or it cannot reach a droid over WiFi.

---

## Updating Intellex

Intellex checks for a newer release by itself once each time it starts (only when there is a network, and it never installs anything on its own). When there is one, the **Maintenance** panel says so; open **Settings** → **Intellex itself** → **Update Intellex**. It downloads the release for your computer, checks it against the release's published checksums, keeps the version you had, and restarts. The first release that can do this is 0.2.0 — an older copy has no **Update Intellex** button, so install 0.2.0 from the link above once.

---

## Where it keeps things

Your settings (the access tokens you have saved for droids among them, in `settings.json`), the updated tool bundles and the offline firmware cache live outside the app, so an app update never disturbs them:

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

Building a standalone executable yourself (the releases are built the same way, on GitHub's machines):

| Platform | Command | Produces |
|---|---|---|
| Windows | `scripts\build-windows.bat` | `dist\Intellex.exe` |
| macOS | `scripts/build-macos.command` | `dist/Intellex.app` and a `.dmg` |

Both scripts fetch the two browser tools, the wikis and the firmware cache **before** building, so the result works offline out of the box.

A copy run from source updates too: **Update Intellex** fast‑forwards the checkout to its branch's newest commits (never over changes of your own), refreshes its Python packages and restarts.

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
