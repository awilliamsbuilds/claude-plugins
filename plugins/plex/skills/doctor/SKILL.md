---
name: doctor
description: >
  Diagnose why other devices can't reach a Plex Media Server running on this Windows machine,
  and walk the user through the fix. Runs a fixed sequence of read-only checks — server up and
  claimed, host network and VPN adapters, Windows Firewall, which clients actually connected
  recently (IPv4 vs IPv6), PIA VPN kill switch / split tunnel, and what plex.tv is advertising
  as the server's address — then matches the evidence against known failure patterns.
  Trigger on: "/plex:doctor", "plex doctor", "plex can't be reached", "devices can't reach plex",
  "plex server unavailable", "plex not showing on tv", "plex app can't find server",
  "plex works on this pc but not other devices", "plex not reachable on lan", "plex remote access broken".
---

You are diagnosing Plex reachability. Plex "works on the server PC" is **not** evidence the
network is fine — local requests never leave the machine. Diagnose from evidence other devices
leave behind (the server log) and from what plex.tv tells clients.

## Rules

- **Checks are read-only.** Everything in Steps 1–6 only reads. Every fix in Step 8 either
  changes the user's Plex account, their VPN, or restarts the server — **describe it and get a
  yes before doing it.**
- **Never print a token.** Mask to the last 4 chars if you must refer to one.
- **Never read `%LOCALAPPDATA%\Plex Media Server\.LocalAdminToken`.** It's a credential; the
  tray app's "Open Plex…" is the supported way to use it (see Pattern B).
- **Don't disconnect a VPN yourself** without asking — it exposes all the machine's traffic
  (torrent clients, Jackett, etc.). Ask the user to pause downloads first.
- Server/machine details come from `~/.claude/plex/config.json` (see the `plex` skill). If it's
  missing, the checks still work against `http://localhost:32400` — don't block on `/plex:init`.

## Step 1 — Server up and claimed

```powershell
$cfg  = Get-Content "$HOME\.claude\plex\config.json" -Raw -ErrorAction SilentlyContinue | ConvertFrom-Json
$base = if ($cfg.server) { $cfg.server.TrimEnd('/') } else { 'http://localhost:32400' }
$reg  = Get-ItemProperty 'HKCU:\Software\Plex, Inc.\Plex Media Server' -ErrorAction SilentlyContinue
$acct = $reg.PlexOnlineToken          # the server's own plex.tv account token — use this for plex.tv calls
[xml]$id = (Invoke-WebRequest -UseBasicParsing "$base/identity").Content
$id.MediaContainer | Select-Object claimed, machineIdentifier, version
```

- Server not answering → it's not running; stop here and say so.
- `claimed="0"` → the server isn't linked to an account; jump to Pattern B's re-claim steps.
- Note `machineIdentifier` — Step 6 matches plex.tv entries against it.
- **Token check:** if `$cfg.token` gets a 401 from `https://plex.tv/api/v2/user`, flag it as stale
  (a re-claim rotates tokens; the local server may keep accepting the old one, which hides it).
  Suggest re-running `/plex:init`. Use `$acct` for the plex.tv calls below.

## Step 2 — Host network

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -notmatch '^(127|169\.254)\.' } |
    Select-Object InterfaceAlias, IPAddress
Get-NetAdapter | Where-Object Status -eq Up | Select-Object Name, InterfaceDescription
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
Get-NetTCPConnection -LocalPort 32400 -State Listen | Select-Object LocalAddress
```

- Record the **LAN IPv4** (the one on the Wi-Fi/Ethernet adapter whose gateway is the router).
- Flag any **VPN adapter** (description matching `Private Internet Access|PIA|NordVPN|WireGuard|
  TAP-Windows|OpenVPN|Mullvad|ExpressVPN|Proton|Surfshark|Wintun`).
- Listening on `0.0.0.0` / `::` is correct. Listening only on one specific address is not.
- `NetworkCategory = Public` is common and **not** itself the cause if the Plex firewall rules
  apply to `Any` profile (Step 3).

## Step 3 — Windows Firewall

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, Enabled, DefaultInboundAction, AllowInboundRules
Get-NetFirewallRule -PolicyStore ActiveStore -Direction Inbound -Action Block -Enabled True -ErrorAction SilentlyContinue |
    Select-Object DisplayName, Profile
Get-NetFirewallRule | Where-Object DisplayName -like '*Plex*' | ForEach-Object {
    [pscustomobject]@{ Name = $_.DisplayName; Enabled = $_.Enabled; Action = $_.Action; Profile = $_.Profile
                       Program = ($_ | Get-NetFirewallApplicationFilter).Program } }
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName FirewallProduct | Select-Object displayName
```

Healthy: an enabled **Allow** rule for `Plex Media Server.exe` on profile `Any` (or one matching
the active network category), no inbound Block rules, `AllowInboundRules = True`, and Windows
Defender as the only firewall product. A third-party firewall product is a separate suspect.

## Step 4 — Who actually connected (the decisive check)

The server log records every request with its source address. This tells you which paths work
regardless of what anyone claims.

```powershell
$logs = Get-ChildItem "$env:LOCALAPPDATA\Plex Media Server\Logs\Plex Media Server*.log"
$lan  = '<LAN IPv4 from Step 2>'
$hits = Select-String -Path $logs -Pattern 'Request: \[' |
    Where-Object { $_.Line -notmatch "\[(::1|127\.0\.0\.1|$([regex]::Escape($lan)))[\]:]" }
# last remote IPv4 and last remote IPv6 request
$hits | Where-Object { $_.Line -match 'Request: \[\d+\.\d+\.\d+\.\d+:' } | Select-Object -Last 3
$hits | Where-Object { $_.Line -match 'Request: \[\[' }                  | Select-Object -Last 3
```

Interpret:
- **Recent IPv6 (`fd..`/`fe80`/global) requests but no recent IPv4 ones** → IPv4 inbound is being
  dropped on this host. Almost always a VPN kill switch → Pattern A.
- **No remote requests at all** → nothing reaches the server: VPN, firewall, or the clients are
  being sent to the wrong address (Step 6).
- **Remote IPv4 requests are arriving** → the network path works; the problem is client-side
  discovery → Step 6 / Pattern B.
- The **date of the last remote IPv4 request** usually pinpoints when it broke (a VPN update, an
  IP change, a re-install) — report it.

## Step 5 — VPN state (PIA)

Only if Step 2 found a PIA adapter. Other VPNs: report the adapter and point at Pattern A's
generic fix (exclude Plex from the tunnel / allow LAN).

```powershell
$pia = 'C:\Program Files\Private Internet Access\piactl.exe'
foreach ($k in 'connectionstate','allowlan','protocol') { "$k = " + (& $pia get $k) }
$s = Get-Content 'C:\Program Files\Private Internet Access\data\settings.json' -Raw | ConvertFrom-Json
$s | Select-Object killswitch, allowLAN, splitTunnelEnabled
$s.splitTunnelRules | Select-Object path, linkTarget, mode
```

Healthy while connected: `splitTunnelEnabled = True` with a rule for Plex set to `mode = exclude`
(what the app shows as **Bypass VPN**). A rule added through the app's picker usually has `path`
= a Start Menu `.lnk` and the real exe in **`linkTarget`** — match `Plex Media Server.exe` against
either field. **`allowLAN = true` is not sufficient** — it has been
observed to still drop inbound IPv4 from the LAN while letting IPv6 through.

## Step 6 — What plex.tv tells clients

Apps (TV, phone, Shield) find the server through plex.tv, not by scanning the LAN. If plex.tv's
address is wrong, apps fail even when a browser pointed at `http://<LAN IP>:32400/web` works.

```powershell
$h = @{ 'X-Plex-Token' = $acct; Accept = 'application/json' }
$q = 'includeHttps=1&X-Plex-Client-Identifier=plex-doctor'
# Parenthesize ConvertFrom-Json: in Windows PowerShell 5.1 a piped JSON array arrives as ONE object
$res = ((Invoke-WebRequest -UseBasicParsing "https://plex.tv/api/v2/resources?$q" -Headers $h).Content | ConvertFrom-Json)
$res | Where-Object { $_.provides -match '(^|,)server(,|$)' } | ForEach-Object {
        "== $($_.name)  id=$($_.clientIdentifier)  presence=$($_.presence)  lastSeen=$($_.lastSeenAt)"
        $_.connections | ForEach-Object { "     $($_.uri)  local=$($_.local)" } }
[xml]$dev = (Invoke-WebRequest -UseBasicParsing 'https://plex.tv/devices.xml' -Headers @{ 'X-Plex-Token' = $acct }).Content
$dev.MediaContainer.Device | Where-Object { $_.provides -match '(^|,)server(,|$)' } | Select-Object name, product, clientIdentifier
```

Check the entry whose `clientIdentifier` equals Step 1's `machineIdentifier`:
- Its local connection should contain the **current LAN IPv4** (as `http://<ip>:32400` or the
  dashed `https://<a-b-c-d>.<hash>.plex.direct:32400` form). A different IP → **stale
  registration** → Pattern B.
- `lastSeenAt` far in the past while the server is running → its updates aren't landing on this
  entry → Pattern B.
- A **second server entry with the same name** whose product is `ClaimPMS4Win` (often with an
  ID that looks like a MAC address, e.g. a VPN adapter's) is a duplicate created by the Windows
  claim helper. Plex's updates can land on it instead of the real entry.

## Step 7 — Report

Give the user one table of checks (✅ / ⚠️ / ❌ with the one-line evidence), then the diagnosis
naming the matched pattern(s) and the specific fix. Lead with the decisive evidence (Step 4 and
Step 6), not the checks that passed. Offer the quick user-side test: open
`http://<LAN IPv4>:32400/web` on a phone — loads = network path fine; doesn't = Pattern A.

## Step 8 — Known patterns and fixes

### Pattern A — VPN drops inbound IPv4 from the LAN
**Evidence:** VPN connected; Step 4 shows remote IPv6 requests (e.g. a Mac) but no recent IPv4;
`http://<LAN IP>:32400/web` doesn't load from a phone; Windows Firewall clean.
**Confirm (ask first):** user pauses downloads and disconnects the VPN; the phone URL now loads.
**Fix (user does it in the PIA app):** Settings → Split Tunnel → enable → Add Application →
`C:\Program Files\Plex\Plex Media Server\Plex Media Server.exe` → **Bypass VPN**. Leave
"All Other Apps" on Use VPN. Reconnect, have the user play something on a phone, then re-run
Step 4 to confirm a fresh remote IPv4 request.

### Pattern B — plex.tv advertises a stale address
**Evidence:** Step 6's real-server entry lists an old IP and/or an old `lastSeenAt`; often a
`ClaimPMS4Win` duplicate holds the current IP. Browser-by-IP works, apps don't.
**Restarting the server does not fix this** — its update lands on the wrong entry.
**Fix — re-claim (user-driven; needs a yes):**
1. Plex Web on the server → Settings → (server) → **General** → "Server claimed by …" → **Remove**.
   Libraries, media, watch history and `machineIdentifier` are untouched. If the user shares
   libraries with others, warn that shares may need redoing.
2. Re-claim via the **system tray Plex icon → "Open Plex…"**. Browser and scripted claims fail:
   an unclaimed recent PMS returns **401 to every untokened request, loopback included**, so
   `POST /myplex/claim?token=claim-…` from a script does not work and Plex Web shows
   "Not authorized".
3. If the browser shows "app.plex.tv wants to access other devices on your local network",
   the user must click **Allow** — blocking it also produces "Not authorized" / no server.
4. Re-run Step 6: the real entry should now list the current LAN IP with `presence=True`.
5. Account → **Authorized Devices**: delete the duplicate **ClaimPMS4Win** entry (match by
   `product` from `devices.xml`, never by name alone). Keep "Plex Media Server" and
   "Plex for Windows".
6. Have the user force-close and reopen the apps. Then re-run `/plex:init` — the re-claim
   rotates the account token.

### Pattern C — Firewall
**Evidence:** Step 3 shows no Allow rule for `Plex Media Server.exe` on the active profile, a
Block rule matching Plex, or a third-party firewall. Fix by adding/enabling the rule (ask first;
needs an elevated shell):
`New-NetFirewallRule -DisplayName 'Plex Media Server' -Direction Inbound -Action Allow -Program 'C:\Program Files\Plex\Plex Media Server\Plex Media Server.exe' -Profile Any`

### Nothing matched
Report the evidence table plainly and say which suspects remain (router client/AP isolation,
clients on a guest network or different subnet, Plex "Network → LAN Networks" / "Preferred
network interface" settings). Don't guess a fix.
