# Using the Tools

Intellex hosts **two** browser tools and attaches both to the same droid link:

| Tool | What it configures |
|---|---|
| **NaviCore config tool** | The animation controller — buttons, switches, knobs, actions, calibration |
| **WCB Wizard** | The WCB boards themselves — mesh, identity, ports, firmware |

Neither is a fork. They are the same files published on GitHub Pages, bundled so they work offline. Anything either wiki tells you about using them applies here unchanged.

---

## Choosing a layout

The launcher offers four, and you can change your mind at any time from the buttons in the top bar:

| Layout | What you get |
|---|---|
| **NaviCore tool** | The droid config tool, full window |
| **WCB** | The Wizard, full window |
| **Side by side** | Both in one window, with a divider you can drag |
| **Separate windows** | The config tool here, the Wizard in its own window — good for a second monitor |

Your choice is remembered, as is the divider position.

---

## Both tools at once, on one link

This is the part worth understanding, because it is not how the browser tools normally work.

There is **one** connection to the droid, and Intellex delivers everything arriving on it to **every** open tool. Both tools stay live at the same time — the Wizard does not have to disconnect for the config tool to work, and neither steals the port from the other.

That is why "Side by side" is genuinely useful: you can watch the mesh in the Wizard while changing an action in the config tool, on one cable.

> **Two tools, two grammars, one pipe.** The NaviCore tool speaks JSON; the Wizard speaks `;`‑prefixed commands. Both travel the same socket and the far end sorts them out, so there is nothing to switch between.

---

## Talking to boards behind a doorway

When you are connected through a WCB or a MgmtRelay, the Wizard sees the whole mesh behind it, not just the board you are plugged into. Boards reached that way behave as though they were tethered — you can pull their configuration, change it, and push it back.

Intellex pulls those configurations **one at a time** rather than all at once. A mesh will drop frames if several boards are asked to dump their settings simultaneously, and a half‑arrived config is worse than a slow one.

---

## The window

The window sizes itself to fit your screen's usable area, so it will not open with its bottom edge behind the taskbar. If you have a small display, the tools scroll normally inside it.

Use **Show log** in the launcher's maintenance section to see what Intellex itself is doing — connections, flashes, updates. It is the first place to look when something behaves oddly, and the log file lives in the folder listed in [[Installing]].
