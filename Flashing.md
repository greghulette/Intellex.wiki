# Flashing

Intellex flashes both a NaviCore controller and a WCB. You use the **same buttons in the same tools** you already know — Intellex quietly does the writing natively instead of through the browser, which is what lets it work over a cable that does not reboot the board, and with no internet.

---

## How to flash

Nothing new to learn:

- **A NaviCore** — the config tool's own firmware controls.
- **A WCB** — the Wizard's firmware step, per board slot.

Everything around the write — saving your port, closing it, showing progress, reconnecting, re‑pushing config afterwards — is the tool's own behaviour and is unchanged.

Two operations exist for a NaviCore:

| | What it writes | Your saved config |
|---|---|---|
| **Update firmware** | Application only | **Kept** |
| **Full wipe** | Everything, including a fresh partition table | **Erased** |

Use *Update firmware* unless you have a reason not to. A full wipe is for recovering a board that will not boot, or moving it between wildly different firmware versions.

---

## Flash size, and why Intellex may refuse

Before downloading anything, Intellex asks the board what it is — chip family and **flash size** — and picks the matching images.

On an ESP32‑S3 this is not a nicety. **The S3 bootloader's header declares the flash size.** Writing the 16 MB bootloader onto an 8 MB board therefore does not fail: the board boots, appears fine, and then silently corrupts NVS, because the partition offsets it believes in do not match the chip it is on. You lose the configuration, later, for no visible reason.

So if a build has no bootloader matching your board's actual flash size, **Intellex refuses the full flash and says so.** That is deliberate and it is not a warning you should look for a way around. An application‑only update is unaffected — it does not touch the bootloader.

Classic ESP32 has a single compiled bootloader and none of this applies.

---

## Choosing a firmware branch

By default both products flash from **`main`**. You can point either at another branch from the launcher's maintenance section, and they are set **independently** — running a WCB feature branch while the droid stays on released NaviCore firmware is the normal case, not an edge case.

CI publishes a real, flashable build for every branch, so this is a first‑class way to work, not a hack.

Two things to know:

> **The branch picks the TOOL as well as the firmware.** A branch build that adds a new config field is unreachable from a `main`‑branch config tool that has no widget for it — and that shows up as "the tool cannot see the new setting", which looks nothing like a version problem. Intellex fetches the matching tool where one is published, and tells you when it has fallen back to `main`.

> **A non‑`main` branch is called out every time** — in the launcher and in the flash log. That is on purpose. The setting persists, and flashing a months‑old branch build having forgotten it was set is a genuinely bad afternoon.

---

## Over the air, through a relay

You do not need a cable to reprogram a board that is already in the droid. Both tools can push firmware **over the air**:

- **NaviCore** — *Update over WCB (OTA)* streams the new firmware through a WCB or relay over ESP‑NOW, verifies it, and reboots. Brick‑safe, and your configuration is kept.
- **The Wizard** — a remote board updates over the mesh automatically; a tethered one goes over the cable.

**This works with no internet.** The image comes from the same local cache a cabled flash uses, so on a con floor — joined to the droid's WiFi, with no route to GitHub — an OTA through the relay still has something to send.

> A **cabled** flash is the different one: it needs a real USB connection, because entering the bootloader requires the DTR/RTS lines that WiFi does not have. That is what OTA exists to avoid.

## Flashing with no internet

Images you have flashed before are kept on disk, and Intellex falls back to them when there is no network. To fill that cache deliberately — which is what you want before a con — see [[Updating and Offline Use]].

The cache is keyed by **product *and* branch**. A build from one branch is never substituted for another, even when that would let a flash proceed: a plausible‑looking image from the wrong branch is worse than an honest failure.
