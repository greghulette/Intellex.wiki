# Troubleshooting

Start with **Settings → Show log** in the launcher. It records what Intellex itself did — what it probed, what answered, what it flashed — and usually names the problem outright.

---

## "routed via 172.30.x.x but no TCP"

The launcher is telling you something precise and useful: **it found a route to the droid's address, but that route leaves by the wrong network adapter.** The address it names is *your* address on whichever interface won, so compare it with the adapter you expect to be using.

A bench laptop routinely has several live interfaces at once — house WiFi, a USB adapter on the droid's AP, wired Ethernet, a VPN. Two causes are common, and they look identical from the app.

### You have no address on the droid's network

Being *associated* to the droid's WiFi is not the same as having an IP on it. If the board's DHCP did not answer, your adapter falls back to a self‑assigned `169.254.x.x` address, no route to `192.168.4.0/24` exists at all, and everything for the droid leaves by whatever default route remains — usually your house WiFi.

Check the adapter's actual address. On Windows:

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias, IPAddress, PrefixOrigin
```

A `169.254.…` address with `PrefixOrigin: WellKnown` means **no lease**.

**Fix: disconnect and reconnect that adapter.** Not a "repair", and not `ipconfig /renew` — a renew only unicasts to a DHCP server it already knows about, and in this state there isn't one. Only a fresh association broadcasts the request that gets you a lease.

### Two networks are using the same subnet

`192.168.4.0/24` is an extremely common default. If anything else you are plugged into uses it — a travel router, a lab network, a dock — then **two interfaces both claim a route to `192.168.4.1`**, and Windows picks by interface metric, not by which one you meant.

The symptom is confusing because the wrong device usually *answers*: the launcher reports something reachable at the right address that is not any of the three it knows.

```powershell
# who wins, and why
Find-NetRoute -RemoteIPAddress 192.168.4.1 | Select IPAddress, InterfaceAlias
Get-NetRoute -AddressFamily IPv4 | Where DestinationPrefix -like '192.168.4.*' |
  Format-Table DestinationPrefix, ifIndex, InterfaceAlias, RouteMetric, InterfaceMetric
```

**Fix: unplug the competing network** — the Ethernet cable, usually — while you work on the droid.

If you need both at once, add host routes for just the droid's addresses via the droid adapter. Do **not** simply lower that adapter's metric: it would also win the *default* route, sending all your internet traffic to a board that has none.

---

## Nothing appears under "Over WiFi"

- Give the board a few seconds after power‑up, then **Rescan**.
- Confirm your OS actually joined the droid's network — Intellex does not join it for you.
- If it says *"something answers on port 80, but it is not a NaviCore, a WCB or a management relay"*, you have almost certainly reached a different device on the same subnet. See above.

---

## It says "Locked droid", or "refused the saved access token"

The board has an **access token** set, and Intellex has none for it — or the one it has is wrong. Select the row, type the token set on the board, and press **Save and connect**. See [[Connecting]] → *Unlocking a droid*.

- **Refused again?** The token must match exactly — it is case‑sensitive. Intellex waits out the board's one‑second lockout before trying the one you just saved, so a right token is not refused for coming too soon.
- **Forgotten the token?** Set a new one on the board over USB — `?WIFI,TOKEN,<token>` on a WCB, or the NaviCore config tool over direct USB — then enter it here.
- **A WCB in JOIN mode that never appears at all** may have no token: from current firmware a JOIN board without one keeps its WiFi off. Its console says `JOIN REFUSED` at boot; set a token over USB and reboot it.

---

## Intellex keeps disconnecting my WiFi

When Intellex is trying to reach a droid over WiFi and cannot, it will **re‑associate the adapter for that network** — because the usual cause is a stale association after a board reboot, and re‑associating is the actual fix.

It only ever touches the adapter associated with the droid's network, never your house WiFi, and it **gives up after a few consecutive failures** rather than retrying forever. If the profile is missing or you are deliberately on another network, the thousandth attempt would fail exactly like the first.

To disable it entirely, start with `--no-auto-bounce`.

---

## The droid reboots when I refresh the page

That is a **browser** behaviour, not an Intellex one — Chrome asserts DTR/RTS when it opens a serial port and offers no way to suppress it. It is the reason this app exists.

If you are seeing it, you are using the config tool in a browser rather than through Intellex. Note that `--browser` mode still routes the serial port through Intellex, so it does not have this problem either.

---

## A flash was refused

If Intellex says there is no bootloader matching your board's flash size, **that is the guard working.** An ESP32‑S3 bootloader declares the flash size in its own header, so writing a mismatched one does not fail — it boots, looks fine, and then silently corrupts your saved configuration.

Use an application‑only update (which does not touch the bootloader), or flash from a build that includes the right size. See [[Flashing]].

---

## The tool cannot see a setting my firmware has

Your firmware and your config tool are on different branches. A branch build that adds a config field is unreachable from a `main`‑branch tool that has no widget for it.

Check the branch under **Settings** in the launcher. Note that not every branch publishes a tool — when one does not, Intellex falls back to `main` and says so in the log.

---

## An update broke a tool

Delete the matching folder from the data directory listed in [[Installing]]. The copy that shipped inside the app is never modified, so Intellex falls straight back to it on the next launch. Nothing else is needed.

---

## The window opens off the bottom of the screen

Fixed — Intellex now sizes and places itself against your screen's usable area rather than assuming a fixed height. If you still see it, you are on an older build.

---

## A black console window flashes

Also fixed. Intellex runs child programs without a console, so nothing should flash. On an older build this was most visible while it retried an unreachable droid.
