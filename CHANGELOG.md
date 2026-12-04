# Change log

SecureVNC Share Proxy, built from the
[Share Proxy specification](https://claude.ai/artifact/4TmW1kdsUvnnJGUQpUhMbh). Each version has its own
installer in `installer\out\SecureVNCShareProxy-<version>-x64.msi`, which upgrades the previous
version in place. Same-version installers refuse to install over each other, so every build that is
handed out gets a new version (`<Version>` in `src\SecureVNC.ShareProxy\SecureVNC.ShareProxy.csproj`).
The matching SecureVNC server changes are in `SecureVNC\CHANGELOG.md`.

## 1.7.0: signed, post-quantum TLS in the manual

The version jumps from 1.5.1 to 1.7.0 to match SecureVNC Server 1.7.0. The proxy's own code is
unchanged.

- **Signed.** `SecureVNCShareProxy.exe` and the MSI are signed by *SecureVNC Project* (SHA-256, with
  a DigiCert timestamp), the same certificate as SecureVNC. `installeruild-msi.ps1` signs both and
  checks the signatures; `-Unsigned` skips that for quick test builds.
- **Post-quantum TLS.** The proxy uses Windows' TLS, so it agrees the hybrid key exchange
  X25519MLKEM768 with browsers once the computer has `X25519_MLKEM768` first in its TLS group list.
  New manual section (Installing > Post-quantum TLS) with the tested results and the
  `Enable-TlsEccCurve` / `Disable-TlsEccCurve` commands. X25519 stays as fallback and the cipher is
  still TLS_AES_256_GCM_SHA384. Tested: with the group enabled, a client offering X25519MLKEM768 got
  it; a client offering only X25519 still connected.

## 1.5.1: a page reload no longer means logging on again

- **The browser logon stays alive while a live session is in use.** Before, only page loads counted as
  activity, so after `sessions.logonIdleMinutes` (15) in a session the logon had quietly expired and a reload
  asked for the Windows password and code again. The absolute lifetime (`logonAbsoluteHours`, 8) and the
  session's own idle timeout (no input) still apply.
- **Reconnect grace** (new settings `sessions.reconnectGraceEnabled`, default **off**, and
  `sessions.reconnectGraceSeconds`, default 20, 1 to 900): when the browser leaves a live session (reload,
  dropped connection), the session and its server connection are kept that long. A reload by the same browser
  logon from the same address rejoins it without logging on to the server again: the proxy answers the page's
  handshake with the server's recorded one, and the page asks for a full screen. Each page load gets its own
  one-time WebSocket token. Not coming back in time ends the session as before. Audit events
  `session.browserLeft` and `session.rejoined`. A file transfer in progress does not survive a reload.
- **The viewer asks before leaving**: a reload or closing the tab during a session shows the browser's
  "Leave site?" question. Disconnect, Change host and an ended session leave without asking.

## 1.5.0: authenticator app codes, admin site on localhost, membership checks

From `SecureVNC\Security_Improvement_Options.md`. Needs SecureVNC server 1.5.0 only for the
server-side items; the proxy works with older servers.

- **One-time codes from an authenticator app (TOTP)** after the Windows password. Codes follow
  RFC 6238 with HMAC-SHA1, 6 digits and 30-second steps, the parameters both Microsoft Authenticator
  and Google Authenticator use, so one QR code works in either app. Settings `mfa.requireForAdmins`
  (default **on**: the admin site, and admins on the user site) and `mfa.requireForUsers` (default
  off: everyone on the user site); `mfa.issuer` is the name the app shows.
  - First logon: a QR code (and the key in text) to scan, confirmed with the first code. Codes are
    checked one step either side for clock drift, and each code works once.
  - Secrets are DPAPI-protected (machine) in `Authenticators.json` in the data folder, per account SID.
  - **Reset** for lost or replaced phones: admin site, new **Security** page, Reset (needs the
    admin's own password); or `SecureVNCShareProxy.exe --reset-authenticator DOMAIN\user` on the proxy
    computer (for the last admin). The account sets up a new app at its next logon.
  - Wrong codes count as failed logons (lockout). Audit events `mfa.enrolled`, `mfa.reset`.
- **Admin site listens on localhost only by default** (`adminSite.listen`: `"localhost"`, `"all"`
  or one of this computer's IP addresses; after a restart) and `adminSite.allowedAddresses` (IPs
  or CIDR ranges; loopback always allowed; applies at once). **Upgrades change behaviour**: an admin
  site used from other computers needs `adminSite.listen` set before or after upgrading (from this
  computer: https://localhost:8443/).
  - Certificates: with `"localhost"` and a configured `viewerCertificateThumbprint` (usually a
    CA-issued certificate for the public name, which does not name localhost) the admin site uses
    the proxy's self-signed certificate, which names localhost and 127.0.0.1. Browsers still warn
    about it unless it is trusted on this computer. `adminSite.certificateThumbprint` picks one.
- **Failed logons counted by account** (SID), so `bob`, `DOMAIN\bob`, `.\bob` and `bob@domain`
  share one count; names that are not accounts count per address only, and at most 10,000 counters
  are kept (no memory flood).
- **Group membership check** every `groups.membershipCheckHours` (default 4; 0 = only at logon), and
  **Check group membership now** on the Security page. Each logged-on account's state and groups are
  read again from Windows (local accounts from this computer; domain accounts from a domain
  controller and an S4U token). Deleted, disabled or locked-out accounts and accounts no longer in
  the needed group lose their logons and live sessions; sessions whose grants now allow only viewing
  become view-only; accounts that cannot be checked keep what they had. Audited as `membership.checked`.

## 1.4.6: dark pages, readable Windows sessions list

- Every page of the viewer site (logon, Your servers, connect, viewer, recordings) is dark now,
  black behind the cards, whatever the browser's light or dark setting. The administration site is
  unchanged.
- The Windows sessions dialog (and the control hand-over one) had no styling of its own, so with the
  browser in dark mode its list showed dark text on a dark background. Both dialogs now look like
  the other viewer dialogs, and the session names are medium grey, readable on dark and on light.
- Connect page: user name and password fields are under each other again.

## 1.4.5: readable Change host list

- The open Change host list showed dark text on a dark background. Its entries are now dark text on
  white; servers that are not connected are grey.

## 1.4.4: Disconnect, Change host and zoom in the web viewer

- **Disconnect** in the viewer toolbar ends the session and goes back to the server list ("Your
  servers"); the proxy logon stays, so another server can be opened without logging on again.
  "Log out" still ends the proxy logon as well. The audit log gives the session's end reason as
  "disconnected by the user" (new browser command `disconnect` on the session's WebSocket).
- **Change host** menu next to it, shown only when the user has access to more than one server
  (the same servers as on "Your servers"): choosing one ends this session and opens that server's
  connect page. Servers that are not connected to the proxy are listed but cannot be chosen.
- **Zoom**: next to "Actual size" / "Fit to window", a zoom group: "−" and "+" step through 25% to
  400%, and the level between them (the fitted scale while fitting) goes back to 100% when clicked.
  It works with the monitor buttons: the zoom applies to the monitor shown.

## 1.4.3: several monitors in the web viewer

- **Monitor buttons in the viewer toolbar** when the remote computer has more than one monitor:
  "All monitors", then one numbered button per monitor (left to right; the tooltip gives its size
  and which is the main display). One chosen shows only that monitor, fitted to the window or at
  actual size; "All monitors" shows the whole desktop again.
- With one monitor chosen, the page asks the server for updates of that monitor only, so less is
  sent. Mouse positions still map to the right place on the remote desktop.
- The list comes from the server (new SecureVNC message `0xFC000600`, server 1.4.8) and is asked
  for again when the desktop size changes; a chosen monitor stays chosen if it is still there.
  Every session may ask, view-only ones too: the relay passes the request and the list on.
- Servers older than 1.4.8 do not offer it, and the viewer then shows no monitor buttons.

## 1.4.2: TLS 1.2 on the server channel, for listed servers only

- New settings (admin site, Settings):
  - `tls12`: `"Deny"` (default) or `"Allow"`.
  - `tls12AllowedHosts`: the server addresses that may use TLS 1.2 when it is `"Allow"`, as IP
    addresses or CIDR ranges, for example `["192.168.0.6"]` or `["10.1.5.0/24"]`.
- For SecureVNC servers on Windows without TLS 1.3 (Windows 10, Windows Server 2019 and older),
  which need SecureVNC 1.4.7 to fall back to TLS 1.2. Every other address still needs TLS 1.3, and
  servers that have TLS 1.3 use it even when listed.
- Covers the server channel only (`channelPort`, 5700): the control connection and each session's
  stream. The viewer and admin web sites stay TLS 1.3 only.
- A server connected with TLS 1.2 is recorded as a warning in the audit log (`server.connected`,
  `tls: Tls12`). A failed handshake is logged with whether TLS 1.2 was allowed for that address.
- Other values are refused when settings are saved. Both settings apply to the next connection,
  without a restart.

## 1.4.1: the server's settings in the admin site

- **Grant options follow the servers' own settings.** In the grant editor:
  - "Special keys" is greyed out when every chosen server blocks Ctrl+Alt+Del;
  - "Windows session selection" when every chosen server has session switching off (or shows only the
    console, or runs as an application);
  - "Audio" when every chosen server has audio off.

  When only some of the chosen servers rule an option out, it stays available and the editor names
  those servers. A greyed-out option keeps the grant's own value: it applies again once the server
  allows it.
- The trusted servers list shows what each server rules out, and its Windows session mode.
- **The last reported settings are kept** in `LastSeen.json`, so the editor and the list work while a
  server is not connected (marked "last reported").
- Sessions enforce the servers' settings too: special keys need the server to allow them, and session
  selection needs session switching on the server.
- **Longer wait for a server's answer:** `sessions.requestTimeoutSeconds` defaults to 150 (was 90).
  A server in the "Connect like Remote Desktop Connection" mode may first sign the user in to Windows.
  An existing `settings.json` that still has the old default (90) is raised to 150 once; any other
  value is kept.
- Goes with SecureVNC server 1.4.6, which reports these settings and shows proxied users their own
  Windows session in that mode. Older servers report none of them, and nothing is greyed out for them.

## 1.4.0: group names and descriptions

- **Auditors group renamed** from `Secure VNC Auditors` to `SecureVNC Auditors`, like the other groups.
  The installer renames an existing group, so its members are kept, and the proxy changes the name in
  an existing `settings.json` when it starts.
- **Group descriptions.** The installer sets a description on each group it creates or finds:
  - `SecureVNC Shared Proxy Users`: members can log on and connect to the servers their grants allow.
  - `SecureVNC Shared Proxy Admins`: members can manage the proxy on its admin site, and connect as
    users do.
  - `SecureVNC Auditors`: members can watch the session recordings of servers that share them.
- The installer now runs `SecureVNCShareProxy.exe --setup-groups` for this, instead of `net localgroup`.
- Goes with SecureVNC server 1.4.0, which uses its own local groups, `SecureVNC Users` and
  `SecureVNC View-only Users`, for Windows logon.

## 1.3.1: OT defaults

New defaults, following the ACSC guidance on remote access to OT. They apply to new installs; an upgrade
keeps the values already saved in its data folder (change them there or in the admin site).

- **Clipboard and file transfer off by default.** A grant whose Clipboard or File transfer is "Default"
  now gets neither (`defaults.clipboard` and `defaults.fileTransfer` are `off` in a new
  `ServerAccess.json`; they were `both` and `single`). Grants that set them explicitly are unchanged. The
  grant form's "Default" now names the install's actual default.
- **Proxy logon idle time 15 minutes** (`sessions.logonIdleMinutes`, was 30): a browser logon with no
  activity for 15 minutes must log on again.

## 1.3.0: audio

- **Audio per grant (decision D34), off by default.** A new grant option, "Audio", lets the user hear
  the remote computer when the server also allows it (`EnableAudio` on SecureVNC 1.3.0, off by
  default). Every grant that applies must allow it. Control and view-only sessions can have it;
  shared views and the Recordings Viewer never do. The `permissions` audit field of
  `session.requested` includes it.
- **Web viewer: "Audio off / Audio on" button**, shown only when audio is allowed and off until the
  user clicks it (browsers allow sound only after the user acts). It plays with Web Audio about a
  tenth of a second behind and skips audio rather than fall more than half a second behind.
  `rfb.js` decodes the audio itself (`SecureVncRfb.Audio`), so it stays usable outside the proxy.
- **The proxy enforces it:** it removes the audio capability from sessions without it, drops audio
  messages either way, and limits the format to the grant's bandwidth profile: LAN as the viewer asks,
  WAN ADPCM mono 24 kHz (96 kbit/s), mobile ADPCM mono 12 kHz (48 kbit/s).

## 1.2.2: agree to session recording

- **Recording notice on the connect page (decision D33).** When the server records sessions, the page
  says "Session recordings have been enabled on this server" and the user must tick "I agree to this
  session being recorded" before logging on to a live session (control, view-only or a shared view).
  The proxy refuses the session without it and records the agreement in the `session.requested` audit
  event. Opening the Recordings Viewer does not ask.

## 1.2.1: company user agreement

- **User agreement on the logon pages (decision D32).** `branding\user-agreement.txt` in the data folder
  (`C:\ProgramData\SecureVNC\ShareProxy\branding`) is created blank as part of the company
  branding and never overwritten. When it has text, the user and admin logon pages show it and users must
  accept it to log on, by Windows sign-in or by user name and password; the proxy enforces this and audits
  the accepted version.

## 1.2.0: saved credentials from .vnc files, bandwidth, Windows sessions, watermark, syslog

Pairs with SecureVNC 1.2.2.

- **Saved credentials from a .vnc file (decision D28).** Besides typed credentials, the grant's
  Credentials dialog takes a .vnc file saved with credentials by SecureVNC Viewer on the proxy
  computer. The proxy keeps the sealed value (DPAPI-protected), matches it to the server by its
  certificate, and the server opens it; the proxy never sees that password. The grant list shows which
  server and address each file is for.
- **.vnc files must be text.** Importing options or credentials refuses anything that is not a small
  UTF-8 INI text file (64 KB at most, no binary data, a `[connection]` or `[options]` section), in the
  page and again on the proxy.
- **Bandwidth profile per grant (D29):** LAN, WAN (16-bit colour, 10 updates a second) or Mobile (8-bit
  colour, 4 a second), enforced by the proxy.
- **Windows session selection per grant (D30):** a controlling web viewer can list the server's console
  and RDP sessions and switch between them.
- **Watermark option** (`viewer.watermark`): user name, IP address, date and time across the web viewer.
- **Syslog target** (`syslog.server`, D31): audit events also go to a syslog server (UDP, RFC 5424).
- **Protocol-agnostic web viewer:** the RFB client is now `rfb.js`, separate from the Share Proxy page
  (`viewer.js`), and decodes 32-, 16- and 8-bit pixels.
- **`filesignatures.json` is static:** only the installed copy is used; the ProgramData override is
  gone.

## 1.1.5: default logo

- **Logo.** The SecureVNC Share Proxy logo is shown at the top of the logon, server list, connect and
  message pages, and in the admin site header in place of the product name. The logon page heading
  is now "Log on".
- **Company branding.** A PNG at `C:\ProgramData\SecureVNC\ShareProxy\branding\logo.png` replaces the
  built-in logo straight away, with no restart, and survives upgrades. Delete it to go back to the
  default. See "Branding" in the README.
- Image files in `web\` are now installed beside the exe; the single-file build no longer bundles them
  into it.

## 1.1.4: program icon

- The proxy uses the SecureVNC server's icon for `SecureVNCShareProxy.exe`, its Programs and Features
  entry, the Start menu "SecureVNC Share Proxy Admin" shortcut and the browser tab (`/favicon.ico` on
  the user and admin sites).

## 1.1.3: Recordings Viewer fix

- **Fixed: "All recordings" went to the server logon page.** The button in the Recordings Viewer now
  returns to this server's list of recorded sessions and refreshes it, on the same page, so the
  server logon is kept. Leaving the page still ends the logon, by design.

## 1.1.2: dashboard links

- **Clickable dashboard.** Each dashboard item opens the matching admin page; the audit items open
  the Audit page filtered to that event type for the last 24 hours. The Audit page gained a "since"
  filter.
- The server settings lines on the dashboard no longer offer `localhost` or `127.0.0.1`: only the
  proxy's DNS name and its network addresses.

## 1.1.1: Recordings fixes, server lines, last seen

- **Fixed: HTTP 500 after logging on to view recordings.** The installer left out `recordings.html`
  and `recordings.js`. The installer build now stops if any published web file is missing from
  `ShareProxy.wxs`.
- **Fixed: servers disconnecting with "no poll".** When a session ended before the server's stream
  was used, the proxy never closed that stream; it now does. (The server side of the fix, which stops
  it blocking while a recordings session ends, is in SecureVNC after 1.2.1.)
- **Copy-ready server lines.** The dashboard's proxy certificate shows the exact
  `address:5700=thumbprint` lines for the SecureVNC Share Proxy tab, one per address, each with a Copy
  button.
- **Last seen.** Trusted servers show when each server was last connected and from which address and
  host name, plus the approval date and certificate expiry, so stale entries (a server restored from
  backup or given a new certificate) are easy to spot. Kept in `LastSeen.json`.

## 1.1.0: schedules, countdowns and the Recordings Viewer

Pairs with SecureVNC 1.2.1.

- **Grant schedules.** A grant can have a weekly Mon–Sun × 24-hour schedule painted per hour:
  Control (green), View-only (light green) or No access. It only narrows what the grant and server
  allow. Outside its hours the share link says when access next opens. A live session turns view-only
  or ends at the hour boundary.
- **Countdowns.** The web viewer counts down the last 10 minutes before a session ends (idle timeout,
  maximum length, expiry, schedule). Shared viewers count down the grace period when the main session
  disconnects, and stopping a share session disconnects its view-only viewers.
- **Recordings Viewer.** Replaces proxy-side recording. Members of `Secure VNC Auditors` get a
  Recordings tab listing servers (greyed out when not connected, not recording or not sharing
  recordings). Opening one asks for a Windows logon to that server, then lists its recorded sessions
  and plays the screenshots it saved, read on demand and never stored on the proxy. Copy, save, drag
  and print are blocked, and each image is watermarked with the viewer's name and the time. Auditors
  no longer use the admin site.
- **VirusTotal exclusions.** `fileTransfer.virusTotal.uploadExcludedExtensions`: allowed file types that
  are never uploaded to VirusTotal (they still get the hash lookup).
- Removed: the proxy's own session recording and its settings.

## 1.0.0: first release

Pairs with SecureVNC 1.2.

- SecureVNC servers connect out to the proxy on port 5700 (TLS 1.3, mutual authentication, servers
  trusted by certificate thumbprint in `TrustedServers.json`), so servers need no inbound port.
- Users log on to port 443 (Windows integrated or user name and password) and use share links and the
  web viewer, with control, view-only, file transfer and clipboard as their grant and the server allow.
  Uploads are checked against file signatures and scanned (Defender, optional VirusTotal).
- The admin site and REST API on port 8443: dashboard, servers (approval), access grants, live
  sessions, audit log and settings.
- Windows service installer with firewall rules, local groups (`SecureVNC Shared Proxy Users`,
  `SecureVNC Shared Proxy Admins`, `Secure VNC Auditors`) and a Start menu shortcut to the admin site.
