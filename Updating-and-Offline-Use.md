# Updating and Offline Use

Intellex is built for a specific working pattern: **get everything current while you have a network, disconnect, join the droid's WiFi, and configure the whole fleet from there.**

On a droid's access point there is no route to GitHub. So anything that reaches for the internet at the moment you need it is broken by design — which is why both the tools and the firmware live on disk.

---

## Before you leave the network

The launcher's right‑hand panel always shows the **Maintenance** lines — Intellex itself, the tools, the firmware and everything else — with an amber dot against anything that needs attention and a count in the top bar. Nothing important can hide behind a collapsed panel.

The buttons themselves live in the **Settings** panel — the **Settings** button at the top of the window opens it. Press all three:

| Button | What it fetches |
|---|---|
| **Update tools** | The current NaviCore config tool and WCB Wizard from GitHub Pages |
| **Download firmware** | Every firmware image you could need, for both products |
| **Download docs** | The NaviCore, WCB and Intellex wikis |

> **"Download firmware" does not touch your boards.** It copies firmware files onto
> your computer so you can flash later with no internet. Flashing a board is done in
> the tools, on the board you choose.

**Download firmware** deliberately over‑fetches — both WCB families, and *both* ESP32‑S3 flash sizes. Which one a given board needs is only knowable once it has been interrogated, and that happens later, when you are offline and it is too late to go and get the other one.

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

## The documentation, offline

**Download docs** stores all three wikis — this one, NaviCore's and the WCB's — on
your computer. **Open docs** reads them in a window of their own, with the same
sidebar and links as on GitHub, and no network involved.

That matters more than it might sound: documentation is what you reach for when
something is not going the way you expected, and on a droid's access point there is
no route to GitHub to read it.

All three are stored together and update together, and the copy is replaced only
once every page has arrived — so a failed download leaves the previous copy intact
rather than half-replacing it.

> **Every picture is downloaded, at full size.** The WCB wiki's assembly photographs
> are 6–7 MB each, so the three wikis together come to about 125 MB. A picture that
> could not be downloaded shows as a link to the online copy instead.

## Updating Intellex itself

New versions of the app are published as releases: **[the latest Intellex](https://github.com/greghulette/Intellex/releases/latest)**. You rarely need that page after the first install — Intellex looks for a newer release by itself once each time it starts (only with a network; it never installs on its own) and says so on its **Maintenance** line. **Settings → Intellex itself → Update Intellex** then downloads the release for your computer, checks it against the release's published checksums, keeps the version you had, and restarts. A droid link drops for a few seconds and comes back. It will not start while a board is being flashed.

A new version of Intellex carries the tools, the wikis and the firmware as they were when it was built, so it never opens with older ones than it shipped — unless you have since fetched newer ones, or the tool for a firmware branch you chose.

## Offline behaviour

Once the cache is filled, everything important works with no network:

- **Both tools** load from disk
- **The wikis** are read from disk
- **Flashing** uses cached images — over a cable, and **over the air**
- **Discovery, connecting, configuring** never needed the internet in the first place

If something genuinely is not cached, you get a clear miss rather than a substitution. Intellex will not quietly hand you `main`'s firmware when you asked for a branch's.

> **Why it fails fast instead of hanging.** On a droid's access point there *is* a default route — it just goes nowhere. So a connection to GitHub does not fail, it **times out**, at around 40 seconds per attempt. Multiplied across a ~35‑file tool update that is tens of minutes of guaranteed failure. Intellex asks once, with a short probe, whether the network is reachable at all before starting a batch — so offline it gives up in about three seconds instead.

---

## What is stored, and where

Everything updatable lives in the data directory listed in [[Installing]] — the two tool bundles, the firmware cache, and your branch settings. It sits outside the application on purpose, so updating or reinstalling Intellex never disturbs it, and so nothing needs administrator rights.

Firmware images are stored under their published filenames, which already carry the version and branch, so different branches cannot collide and switching between them invalidates nothing.
