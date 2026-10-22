# Connecting

When Intellex opens it shows the **launcher**: everything it can reach on the left, and a panel on the right telling you what you have picked and what will happen.

Pick a device, choose a layout if you want something other than the last one, then press **Connect and open**. Nothing happens until you press it — clicking a row only selects it, so a misclick costs you nothing.

The list holds cables and networks together, with **All / WiFi / USB** tabs to narrow it. Both routes end at the same place: the page you use is identical either way, and only the far end of the link differs.

---

## Over USB

Plug a cable into the droid or into any WCB and pick the port. On Windows these look like `COM12`; on macOS like `/dev/cu.usbmodem…`.

Intellex opens the port **without asserting DTR or RTS**. This matters more than it sounds: a browser cannot avoid asserting them, which is why the board reboots every time you refresh the config tool in Chrome. Here it does not.

You do not have to know what you plugged into. Plug into a WCB and the WCB Wizard reaches it directly; the NaviCore tool reaches the droid *through* it over the mesh.

---

## Over WiFi

Join the droid's WiFi network from your operating system first — Intellex does not join it for you. Then it probes the two addresses that matter and reports what actually answered.

Three different things can be hosting that network, and **the address does not tell you which**:

| What is hosting | Where it sits | How the launcher labels it |
|---|---|---|
| **NaviCore** | `192.168.4.1` | *NaviCore* + firmware version |
| **A WCB** | `192.168.4.1` | its alias and board number, e.g. *Body (WCB #1)* |
| **A MgmtRelay** | `192.168.4.19` | *Mgmt Relay*, plus the boards it can see |

Every ESP32 SoftAP defaults to `192.168.4.1`, and the WCB firmware deliberately stays there — moving it to a per‑board address breaks DHCP so clients never get a lease. So Intellex **asks** each host what it is rather than guessing from the address, and shows you the answer.

A WCB or a relay is a **doorway**: connect through it and you reach everything on the mesh behind it. The launcher shows what each doorway can see, so you know before you click:

```
Body at 192.168.4.1
a WCB, and the way to the mesh · WCB #1 · sees Dome, Mgmt Relay 1.2, NaviCore v0.2.0…
```

### Which adapter reached it

Each WiFi entry also reports **which of your network adapters** carried the traffic. This is not trivia. A laptop at a bench routinely has several live interfaces — house WiFi, a USB adapter on the droid's AP, Ethernet, a VPN — and when the wrong one wins, "cannot reach the droid" and "reached the wrong thing" look identical from the app's side.

If an entry looks wrong, read that line first. [[Troubleshooting]] covers what to do about it.

### Unlocking a droid

A NaviCore, a WCB or a management relay can have an **access token** set — the login for its WiFi console. A WCB that joins a network always has one. Until something logs in, a board like that answers nothing at all, so the launcher cannot tell yet what it is. It lists it as a **locked droid**:

```
Locked droid at 192.168.4.1
needs its access token · "R2-Dome" (192.168.4.1) · via Wi-Fi 2
```

Select it and a box above **Connect and open** asks for the token. Type the one set on the board and press **Save and connect**. Intellex logs in, asks the board what it is, and connects to it as whatever it turns out to be — a WCB or a relay still gets its doorway to the mesh.

The token is the one in the board's WiFi settings: the **Access Token** field in the WCB Wizard (or `?WIFI,TOKEN,<token>` on a WCB's console), or the access token in the NaviCore config tool's droid‑WiFi settings.

- **Remembered, per board.** You type a token once. Intellex keeps it on this computer and logs in with it every time it connects to that board, from then on.
- **Sent to that board alone, and only when it asks.** Every droid's access point is `192.168.4.1`, so a token is filed under the board itself — its hardware address — never under the address. Joining another droid's network cannot hand one droid's token to the next. A board with no token, or on firmware from before tokens, is never sent one.
- **A board that changes how it connects may ask once more.** Its radio has a different hardware address when it hosts its own network and when it joins a router, so a board moved from one to the other asks for its token again.
- **USB needs none.** A token guards WiFi connections only; over a cable nothing changes.

**If the board refuses the token**, the row says *refused the saved access token* and the box asks again. Intellex never resends a token the board has refused: each wrong try locks the board's sign‑in for a second, for every app connected to it. Type the right one and save.

**If a board asks while a tool is open** — someone changed its token, say — a banner across the top of the tool asks for it, and the top bar says *needs its access token*. Intellex holds the link meanwhile, and logs in as soon as you press **Save**.

The tokens live in Intellex's settings file, in the data folder listed in [[Installing]] — in plain text, the same way a WCB's backup carries its token. They never appear in the log.

---

## If nothing is found

- **Rescan** — probes again. Boards take a few seconds after power‑up.
- **Open the tool anyway** — opens the config tool with no link attached. Useful for editing a saved config, browsing the command library, or flashing a board you are about to plug in.

The launcher keeps watching on its own for a couple of minutes when it can see something that is not answering yet, so a board still booting turns up without you pressing anything.

## Light and dark

The **Light mode / Dark mode** button in the top bar switches the theme, and the choice is remembered. On a first run it follows whatever your operating system is set to.

---

## Changing the link later

You do not have to go back to the launcher. The **connection link at the top‑right of the window** shows what you are attached to; click it to pick something else. The tools stay open and simply re‑attach.
