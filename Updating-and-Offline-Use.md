# Updating and Offline Use

Intellex is built for a specific working pattern: **get everything current while you have a network, disconnect, join the droid's WiFi, and configure the whole fleet from there.**

On a droid's access point there is no route to GitHub. So anything that reaches for the internet at the moment you need it is broken by design — which is why both the tools and the firmware live on disk.

---

## Before you leave the network

Two buttons in the launcher's maintenance section. Press both:

| Button | What it fetches |
|---|---|
| **Update tools** | The current NaviCore config tool and WCB Wizard from GitHub Pages |
| **Update firmware** | Every firmware image you could need, for both products |

**Update firmware** deliberately over‑fetches — both WCB families, and *both* ESP32‑S3 flash sizes. Which one a given board needs is only knowable once it has been interrogated, and that happens later, when you are offline and it is too late to go and get the other one.

---

## Updating the tools

The tools are not forked, so an update is simply "fetch the current published version". A tool is more than its `index.html` — the config tool is about 30 files, the Wizard about 16, plus images and the command library, and a mismatched set fails in confusing ways. Intellex fetches the whole set or none of it.

Each update is **atomic and revertible**:

1. Download to a temporary folder
2. Verify it
3. Swap it into place

The copy that **shipped inside the app is never touched**. If an update ever leaves a tool broken, delete the matching folder from the data directory in [[Installing]] and Intellex falls straight back to the version it shipped with. That is the whole recovery procedure.

The two tools update as **separate** swaps. They are different repos on different release cadences, so one failing must never roll back the other.

### Which version am I on?

Each tool carries its own version stamp, written by its repo's pre‑commit hook, and Intellex reads it to tell you whether an update is available:

- **NaviCore config tool** — the timestamp in the page footer
- **WCB Wizard** — its internal `UI_VERSION`

---

## Offline behaviour

Once the cache is filled, everything important works with no network:

- **Both tools** load from disk
- **Flashing** uses cached images
- **Discovery, connecting, configuring** never needed the internet in the first place

If something genuinely is not cached, you get a clear miss rather than a substitution. Intellex will not quietly hand you `main`'s firmware when you asked for a branch's.

> **Why it fails fast instead of hanging.** On a droid's access point there *is* a default route — it just goes nowhere. So a connection to GitHub does not fail, it **times out**, at around 40 seconds per attempt. Multiplied across a ~35‑file tool update that is tens of minutes of guaranteed failure. Intellex asks once, with a short probe, whether the network is reachable at all before starting a batch — so offline it gives up in about three seconds instead.

---

## What is stored, and where

Everything updatable lives in the data directory listed in [[Installing]] — the two tool bundles, the firmware cache, and your branch settings. It sits outside the application on purpose, so updating or reinstalling Intellex never disturbs it, and so nothing needs administrator rights.

Firmware images are stored under their published filenames, which already carry the version and branch, so different branches cannot collide and switching between them invalidates nothing.
