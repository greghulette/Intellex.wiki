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
