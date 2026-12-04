# SecureVNC Share Proxy manual

For Share Proxy 1.5.1 and SecureVNC Server 1.5.1. Version changes are in [CHANGELOG.md](CHANGELOG.md).

SecureVNC Share Proxy is a Windows service that lets people use SecureVNC servers from a web
browser, without opening any inbound port on those servers. Each server connects **out** to the
proxy and keeps that connection open. Users log on to the proxy's web site with their Windows
account and a one-time code. The proxy then asks the server for a session, and relays the screen
to the browser.

Contents:

1. [Architecture, ports and traffic](#1-architecture-ports-and-traffic)
2. [Installing](#2-installing)
3. [Connecting a SecureVNC server](#3-connecting-a-securevnc-server)
4. [Features](#4-features)
5. [The web interface](#5-the-web-interface)
6. [One-time codes (TOTP)](#6-one-time-codes-totp)
7. [The settings.json file](#7-the-settingsjson-file)
8. [Other files in the data folder](#8-other-files-in-the-data-folder)
9. [Command line](#9-command-line)
10. [Audit events](#10-audit-events)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Architecture, ports and traffic

![Components, ports and traffic](docs/images/architecture.svg)

### Ports

| Port | Direction | Protocol | Used by | Setting |
| --- | --- | --- | --- | --- |
| **443** | browsers → proxy | HTTPS and WebSocket (WSS), TLS 1.3 only | The user site: logon, one-time code, Your servers, the web viewer, share links, Recordings Viewer | `viewerPort` |
| **8443** | admin browser → proxy | HTTPS, TLS 1.3 only | The admin site `/admin/` and its REST API `/admin/api/v1`. Listens on **localhost only** by default | `adminPort`, `adminSite` |
| **5700** | SecureVNC servers → proxy | TLS 1.3 with mutual certificate authentication (TLS 1.2 only for listed addresses) | Each server's control connection, plus one stream connection per session | `channelPort` |
| 5900 | viewers → server | RFB | SecureVNC Viewer straight to a server. **Not used by the proxy.** Off in "Share Proxy only" mode | server setting |
| 5800 | browsers → server | HTTPS, TLS 1.3 | The server's own Web Access. **Not used by the proxy.** Off in "Share Proxy only" mode | server setting |
| 88, 389, 445, RPC | proxy and servers → domain controller | Kerberos, LDAP, SMB/RPC | Windows logons and group membership checks for domain accounts | — |
| 514 | proxy → syslog | UDP, RFC 5424 | Audit events (optional) | `syslog.server` |
| 443 | proxy → virustotal.com | HTTPS | Hash lookups of transferred files, and optional uploads | `fileTransfer.virusTotal` |

The MSI adds Windows Firewall rules for 443 and 5700 for the proxy program only. It opens 8443
only when `ADMIN_FIREWALL=1` is given.

### Why the server connects out

A SecureVNC server in "Share Proxy only" mode listens on no port at all: "Listen for direct
viewers" is unticked and Web Access is off. It opens one TLS connection to the proxy and keeps it
open. When a user asks for a session, the proxy answers the server's waiting poll with the request.
The server then opens a second connection for that session's screen data. Nothing on the OT or site
network has to accept a connection from outside, and only one outbound rule (server → proxy:5700)
is needed.

### How a session is set up

![How a proxied session is set up](docs/images/session-flow.svg)

1. **The server connects out** to `proxy:5700`. Both sides show certificates:
   - The server checks that the proxy's certificate has the SHA-256 thumbprint it was given.
   - The proxy checks that the server's thumbprint is an enabled entry in `TrustedServers.json`.
   - An unknown server is refused and listed under **Servers → Waiting for approval**.
   - A trusted server gets a WELCOME and then sends POLL frames. The proxy holds each poll open
     for up to `sessions.longPollSeconds` (a long poll).
2. **The user logs on to the proxy** on port 443:
   - Windows checks the password, the account's state and membership of
     `SecureVNC Shared Proxy Users`.
   - If a one-time code is needed, the user gives it next.
   - The browser gets a logon cookie.
3. **The user opens a server.** The proxy works out the user's rights from the grants for that user
   and server, the schedule and expiry, and what the server itself allows. It then sends
   SESSION_REQUEST as the answer to the server's waiting poll.
4. **The server checks the Windows logon itself**, unless the grant uses saved credentials:
   - The account must be in `SecureVNC Users` or `SecureVNC View-only Users`.
   - The server may also ask the person at its console.
   - It then answers SESSION_ACCEPT or SESSION_DENY. After accepting, it opens a new TLS connection
     to 5700 that starts with STREAM_HELLO and then carries the session's RFB data.
5. **The session runs.**
   - The browser uses a WebSocket (`wss://proxy/ws/<session>`) with a one-time token for each page
     load.
   - The proxy relays between the browser and the server, and applies the rules: view-only, the
     clipboard direction, special keys, the bandwidth profile, file transfer scanning, idle and
     maximum time, and the schedule.
   - When rights change (a grant is edited, the schedule changes, a membership check runs) the
     proxy sends POLICY_UPDATE or ends the session.

Every control frame on the server channel is a 1-byte type, a 4-byte big-endian length and a UTF-8
JSON object (at most 256 KB). The frame types are HELLO, WELCOME, REJECT, POLL, NONE,
SESSION_REQUEST, SESSION_ACCEPT, SESSION_DENY, SESSION_END, POLICY_UPDATE, STREAM_HELLO, OPTIONS
and CONTROL_EVENT.

### Who is who: Windows groups

| Group | Where | Gives |
| --- | --- | --- |
| `SecureVNC Shared Proxy Users` | proxy computer | Logon to the user site. What a user can open is decided by grants |
| `SecureVNC Shared Proxy Admins` | proxy computer | Logon to the admin site (and the user site) |
| `SecureVNC Auditors` | proxy computer | The Recordings Viewer on the user site (with a grant that has the `recordings` mode) |
| `SecureVNC Users` | each server | Full control in a session on that server |
| `SecureVNC View-only Users` | each server | View-only sessions on that server |
| `SecureVNC Admins` | each server | Changing the server's settings and reading its log. While it has no members, elevated local Administrators can |

Add domain users or domain groups to these local groups. The proxy group names can be changed in
`settings.json` (`groups`).

---

## 2. Installing

### Share Proxy

Requirements: Windows 11 or Windows Server 2022 or later (TLS 1.3 in SChannel), 64-bit. The MSI is
self-contained, so no .NET runtime is needed.

```powershell
msiexec /i SecureVNCShareProxy-1.5.1.0-x64.msi
msiexec /i SecureVNCShareProxy-1.5.1.0-x64.msi /qn ADMIN_ACCOUNT="CONTOSO\Proxy Admins" ADMIN_FIREWALL=1
```

| MSI property | Default | Meaning |
| --- | --- | --- |
| `ADMIN_ACCOUNT` | the installing user (interactive installs) | Added to `SecureVNC Shared Proxy Admins` |
| `START_SERVICE` | 1 | Start the service at the end. Use 0 if port 443 is taken (for example by IIS) until you change `viewerPort` |
| `ADD_FIREWALL` | 1 | Firewall rules for 443 and 5700 |
| `ADMIN_FIREWALL` | 0 | Also open 8443. This is only useful when `adminSite.listen` is not `localhost` |

The MSI installs to `C:\Program Files\SecureVNC\ShareProxy` and does the following:

- registers the **SecureVNCShareProxy** service (LocalSystem, automatic start, restarts on failure);
- creates the three proxy groups;
- adds a Start menu shortcut to `https://localhost:8443/admin/`.

Uninstalling keeps the data folder, the proxy certificate and the groups.

The first time it starts, the proxy creates a self-signed certificate called "SecureVNC Share
Proxy" in Local Computer\Personal and uses it for all three ports. For the user site you will
normally want a CA-issued certificate for the public name instead (`viewerCertificateThumbprint`,
see [section 7](#7-the-settingsjson-file)).

### SecureVNC Server

Install `securevnc-1.5.1-setup-64bit.msi` (or `-32bit`) on each computer to be reached. The
installer creates `SecureVNC Users`, `SecureVNC View-only Users` and `SecureVNC Admins`. If
`SecureVNC Users` is empty, it reminds you to add members. You can add them in Computer Management
or from an elevated command prompt:

```powershell
net localgroup "SecureVNC Users" "CONTOSO\OT Engineers" /add
```

### Post-quantum TLS (X25519MLKEM768)

The proxy's three ports and the SecureVNC server use Windows' own TLS (SChannel). Windows 11
24H2/25H2 with KB5089573 or later, and Windows Server 2025 with KB5099536, can agree the hybrid key
exchange **X25519MLKEM768** (X25519 plus ML-KEM-768) in TLS 1.3, but it is off until it is first in
the computer's TLS group list. The setting is computer-wide: it applies to the proxy, the SecureVNC
server and every other program on the computer that uses Windows TLS. The SecureVNC Server 1.7.0
installer can turn it on (the tick box "Enable post-quantum encryption (X25519MLKEM768) for TLS on
this computer", or `ENABLE_PQC_TLS=1`); on the proxy computer use the command below.

The table shows what clients get, tested against the Share Proxy on port 443 with OpenSSL 3.5
(`openssl s_client -connect 127.0.0.1:443 -tls1_3 -groups <groups>`):

| Computer's TLS groups | Client offers only X25519MLKEM768 | Client offers only X25519 | Client offers both (current browsers) |
| --- | --- | --- | --- |
| Windows default: curve25519, NistP256, NistP384 | refused | X25519, TLS_AES_256_GCM_SHA384 | X25519, TLS_AES_256_GCM_SHA384 |
| Post-quantum enabled: **X25519_MLKEM768** first, then the defaults | **X25519MLKEM768**, TLS_AES_256_GCM_SHA384 | X25519, TLS_AES_256_GCM_SHA384 | **X25519MLKEM768**, TLS_AES_256_GCM_SHA384 |

The cipher is TLS_AES_256_GCM_SHA384 in every case. Clients without ML-KEM fall back to X25519.

To enable or disable it by hand, from an elevated PowerShell (it takes effect for new connections
at once, without a restart):

```powershell
Enable-TlsEccCurve -Name X25519_MLKEM768 -Position 0
```

```powershell
Disable-TlsEccCurve -Name X25519_MLKEM768
```

Check the list with `Get-TlsEccCurve`: `X25519_MLKEM768` should be first. Group Policy (Network >
SSL Configuration Settings > ECC Curve Order) overrides both the cmdlets and the installer option.

---

## 3. Connecting a SecureVNC server

1. On the admin site's **Dashboard**, copy the proxy's SHA-256 thumbprint, or the ready-made line
   for the server.
2. On the server, open the SecureVNC settings window and go to the **Share Proxy** tab. Tick
   "Connect out to these Share Proxy servers" and add one line per proxy:
   `shareproxy.contoso.com:5700=<proxy SHA-256>`. For a proxy on the same computer, use
   `localhost:5700=<thumbprint>`.
3. For "Share Proxy only" mode, untick "Listen for direct viewers" on the **Server** tab and leave
   **Web Access** off.
4. On the admin site, the server appears under **Servers → Waiting for approval**. Check that the
   host name, address and thumbprint are the ones you expect, then click **Approve**.
5. Under **Access**, add a grant that gives a user or group access to the server.

The server's settings related to the proxy (in the registry under `HKLM\Software\SecureVNC\Server`, or in the INI file):

| Value | Default | Meaning |
| --- | --- | --- |
| `ShareProxyEnabled` | 0 | Connect out to the proxies listed below |
| `ShareProxyHosts` | — | `host:port=<SHA-256>`, several separated by `;` |
| `ShareProxyMultiControl` | 0 | Several users may have control at the same time (otherwise control is handed over on request) |
| `ShareProxyControlRequestSec` | 30 | How long a control request waits for the current controller |
| `ShareProxyMaxSessions` | 4 | Proxied sessions at the same time |
| `ShareProxyMaxFileMB` | 500 | File transfer size limit on the server side |
| `ShareSessionUrlGraceMin` | 10 | How long share session URLs stay valid after the main session drops |
| `ShareProxyAllowRecordings` / `ShareProxyRecordingsGroup` | 1 / empty | Serve this server's session recordings to the Recordings Viewer; the group that may open them (empty = local Administrators) |
| `FileTransferAllowedExtensions` | `.7z .zip .jpg …` | File types the server accepts |

What the proxy allows is never more than the server allows. For example, if file transfer is off
on the server, no grant can turn it on.

---

## 4. Features

### Access control

- **Windows accounts only.** The proxy has no accounts of its own. Users log on with Windows
  integrated sign-in (Kerberos/NTLM in the browser) or with a user name and password form
  (`logon.allowFormsLogon`), both checked by Windows.
- **Groups and grants.** Membership of `SecureVNC Shared Proxy Users` lets a user log on. A
  **grant** says which servers (by name or by tag) a user or group may open, and how:
  - modes: Control, View only, Recordings;
  - server logon method;
  - file transfer, clipboard and special keys;
  - Windows session selection and audio;
  - bandwidth profile;
  - weekly schedule and expiry.
- **Effective rights** are the intersection of the server's own settings, every grant that applies
  and the proxy's settings. Use **Access → Test access** to see the result for a user and server.
- **Weekly schedules** are set per grant on a Mon–Sun × 24-hour grid: Control, View-only or No
  access. Outside its hours the link says when access opens again. A live session turns view-only
  or ends at the hour boundary (checked every 5 seconds).
- **Server logon methods**, tried in this order:
  - **Prompted:** the user types their Windows account for the server on the connect page.
  - **Saved credentials:** a user name and password stored encrypted with DPAPI, or a `.vnc` file
    saved by SecureVNC Viewer on the proxy computer. The `.vnc` file is sealed to one server's
    certificate and this proxy's address, so the proxy never sees that password.
  - **Passthrough:** Kerberos constrained delegation, which is not implemented yet.
- **Lockout.** `logon.lockoutFailures` failed logons (5) within `logon.lockoutMinutes` (15) lock an
  account, counted by its Windows SID, so `bob`, `DOMAIN\bob` and `bob@domain` share one count. The
  same limit applies per address. Wrong one-time codes count as failures.
- **One-time codes (TOTP)** from Microsoft or Google Authenticator: on by default for admins, and
  optional for users. See [section 6](#6-one-time-codes-totp).
- **Group membership checks.** Every `groups.membershipCheckHours` (4), the proxy reads each
  logged-on account's state and groups from Windows again:
  - Accounts that were removed from a group, disabled, locked out or deleted lose their logon and
    their live sessions.
  - Sessions whose grants now allow only viewing become view-only.

  **Security → Check group membership now** runs the check at once.

### Sessions

- **Web viewer.** The viewer runs in any modern browser, with no plug-in. It offers fit to window
  or actual size, zoom from 25% to 400%, full screen, one button per monitor, and Ctrl+Alt+Del.
- **Control hand-over.** By default one user has control at a time. Others can ask with **Request
  control**, and the current controller is asked to hand it over or keep it. On servers with
  `ShareProxyMultiControl` turned on, several users can have control at once.
- **Timeouts.**
  - A session ends after `sessions.idleTimeoutMinutes` (15) without input, and after
    `sessions.maxDurationMinutes` (240) at most. A grant's own maximum can be shorter.
  - For the last 10 minutes before a session ends, the viewer counts down.
- **Logon lifetime.** The proxy logon lasts `sessions.logonIdleMinutes` (15) without activity and
  `sessions.logonAbsoluteHours` (8) at most. A live session counts as activity.
- **Reconnect grace** (off by default). A reload or a dropped connection can rejoin the same
  session for `sessions.reconnectGraceSeconds` (20; 1 to 900). See the diagram under
  [Links](#links-and-sharing).
- **Bandwidth profiles** (per grant):
  - LAN: 32-bit colour, no limit.
  - WAN: 16-bit colour, 10 updates a second.
  - Mobile: 8-bit colour, 4 updates a second.

  With several grants, the most frugal profile applies.
- **Windows session selection** (grant, needs Control). Lists the server's console and RDP sessions
  and switches which one is shown. The server must run as a service.
- **Audio** (grant, off by default). Plays what the remote computer plays. The server must allow it
  too, and each user turns it on in the viewer.
- **Watermark** (`viewer.watermark`). Repeats the user name, their address and the time across the
  screen.
- **Admin actions on live sessions.** On the **Live sessions** page, an admin can make any session
  view-only or end it.

### Data in and out

- **Clipboard** (grant): off by default. It can be allowed both ways, server to browser only, or
  browser to server only.
- **File transfer** (grant): off by default. When allowed, one file at a time goes through this
  pipeline on the proxy before it is delivered:
  1. The file type is checked against `fileTransfer.allowedExtensions`, the server's own list and
     the server entry's list.
  2. The content is checked against the file signature list, so a renamed `.exe` is caught.
     Encrypted archives are refused unless `allowEncryptedArchives` is on.
  3. Microsoft Defender scans the file on demand.
  4. Optionally, VirusTotal looks up the file's hash. Unknown files can also be uploaded, except the
     types listed in `uploadExcludedExtensions`.
  5. A read-only copy, with a `.log` of who, when and which server, is kept in `FileTransfers\`.
     Only the newest `fileTransfer.retentionMB` (2 GB) are kept.

  A scan error or timeout blocks the file while `blockOnScanError` is true (the default).
- **Recordings Viewer.** For members of `SecureVNC Auditors` with a grant in the `recordings` mode.
  It plays the screenshots a server recorded. The images are read from the server on demand and
  never stored on the proxy. Each image carries a watermark, and copying, saving, dragging and
  printing are blocked.
- **Agree to recording.** On a server that records sessions, the connect page says so and the user
  must agree before the session starts.

### Links and sharing

![Links: server share links, share session URLs, reconnect grace](docs/images/sharing.svg)

### Audit and integration

- **Audit log.** Each event is written to:
  - `logs\audit-YYYYMMDD.jsonl` (one JSON object per line);
  - the Windows Application event log (source "SecureVNC Share Proxy");
  - optionally, syslog.

  The **Audit** page searches the log and exports CSV. See [section 10](#10-audit-events).
- **Syslog** (`syslog.server`): RFC 5424 over UDP, facility local0, app name `SecureVNCShareProxy`.
- **REST API** under `/admin/api/v1` on the admin site, used by the admin pages themselves.
  Requests need the same logon cookie (and one-time code) as the pages.
- **Health check:** `GET https://localhost:8443/admin/health` returns `status`, the number of
  connected `servers` and the number of active `sessions`, without a logon.

### Branding and agreement

- **Logo:** put a PNG at `C:\ProgramData\SecureVNC\ShareProxy\branding\logo.png`. It replaces the
  built-in logo at once, and survives upgrades. A wide logo works best: up to 324 px wide on the
  pages and 40 px high in the admin header.
- **User agreement:** `branding\user-agreement.txt` is created blank. When it has text, users must
  tick "I have read and accept the user agreement" to log on. Logon events record the version
  accepted (the first 16 hex digits of its SHA-256). Lines that start with `#` are not shown.
- **Banner:** the `banner` setting shows a line of text on the logon page.

---

## 5. The web interface

### User site (`https://<proxy>/`)

| Page | What it does |
| --- | --- |
| **Log on** (`/logon`) | **Use my Windows sign-in** (integrated) or a **User name / Password** form. Shows the banner and, if one is set, the user agreement with its tick box |
| **One-time code** (`/logon/code`) | The 6-digit code from the authenticator app, or the first-time setup with a QR code. See [section 6](#6-one-time-codes-totp) |
| **Your servers** (`/`) | Every server the user's grants cover, marked **Online** or **Not connected**. Auditors also see a **Recordings** tab |
| **Connect** (`/s/<link>`) | The server's name and state. Asks for the server logon when the grant uses Prompted logon, and for agreement when the server records sessions. **Connect** starts the session |
| **Viewer** (`/view/<session>`) | The remote screen and the toolbar (below) |
| **Shared view** (`/share/<token>`) | The same viewer, watch-only, for someone who was sent a share session URL |
| **Recordings** (`/recordings/…`) | A list of recorded sessions by date (From / To, Refresh), and a player (Previous, Play, Next, Back to the list) |

Viewer toolbar, from left to right. Buttons the session's rights do not allow are hidden or greyed out.

| Control | Action |
| --- | --- |
| **Request control** | Asks the user who has control to hand it over (shown when another user has it) |
| **Ctrl+Alt+Del** | Sends Ctrl+Alt+Del (needs special keys) |
| Monitor buttons | **All monitors**, or one numbered button per monitor |
| **Actual size / Fit to window** | Switches scaling |
| **−  100%  +** | Zoom from 25% to 400%. Click the level to go back to 100% |
| **Full screen** | Browser full screen |
| **File transfer** | Opens the file dialog: browse the remote folders (**Up**), **Upload a file…**, **Download**, **Cancel** |
| **Windows sessions** | Lists console and RDP sessions: **Follow the active session**, **Console**, or pick one |
| **Audio off / on** | Plays the remote computer's audio |
| **Share session** | Creates a share session URL, with **Copy** and **Stop sharing** |
| Change host | A list of the user's other servers. Choosing one ends this session and opens that server |
| **Disconnect** | Ends the session and goes back to Your servers. The proxy logon stays |
| **Log out** | Ends the session and the proxy logon |

Reloading or closing the tab during a session first shows the browser's "Leave site?" question.

### Admin site (`https://localhost:8443/admin/`)

Only members of `SecureVNC Shared Proxy Admins` can log on, with a one-time code (default). By
default the site can be reached only from the proxy computer itself. See `adminSite` in
[section 7](#7-the-settingsjson-file).

| Page | What it does |
| --- | --- |
| **Dashboard** | Tiles: connected servers, trusted servers, waiting for approval, live sessions, and in the last 24 hours failed logons, untrusted connection attempts and blocked files. Below them, the proxy certificate's SHA-256 thumbprint, a ready line (**Copy**) for each server's Share Proxy tab, and certificates that are about to expire |
| **Servers** | **Waiting for approval:** servers that connected with an unknown certificate (**Approve**, **Remove**). **Trusted servers:** each server's state, what it rules out, and its last report, with **Edit**, **Disconnect**, **Rotate link** and **Disable link** / **Enable link** |
| Server editor | Display name, Enabled, Tags, **Allow session sharing**, allowed file types, file size limit, retention, allowed source ranges (CIDR), next certificate thumbprint (rollover), notes |
| **Access** | The grants list, **Add a grant**, and **Test access** (user + server → effective rights and why) |
| Grant editor | User or group, servers or server tags, modes, server logon methods, file transfer, clipboard, special keys, session selection, audio, bandwidth, expiry, weekly schedule (paint the grid, with presets), and **Import options from a .vnc file**. Options a server rules out are greyed out, with the server named |
| Saved credentials | The grant's **Credentials** button: a typed user name and password, or a `.vnc` file saved with credentials. Saving or removing them asks for the admin's own password |
| **Live sessions** | User, server, mode, control, logon method, start time and data. Each row has **View only** and **Terminate** |
| **Audit** | Search by text, event type and period, and **Export CSV** |
| **Security** | **Group membership:** when it last ran and **Check group membership now**. **Authenticator apps:** the enrolled accounts, each with **Reset** |
| **Settings** | `settings.json` as editable JSON, a **VirusTotal API key** box (stored encrypted, never shown again) and **Save settings** |

Changes to `TrustedServers.json` and `ServerAccess.json` carry a revision number. If two admins
edit at the same time, the second save is refused instead of overwriting the first. The previous
20 versions of each file are kept in `history\`.

---

## 6. One-time codes (TOTP)

![Logon with a one-time code](docs/images/totp-logon.svg)

### When a code is needed

| Setting | Default | Effect |
| --- | --- | --- |
| `mfa.requireForAdmins` | `true` | Every admin site logon needs a code. On the user site, members of the Admins group need one too |
| `mfa.requireForUsers` | `false` | Every user site logon needs a code |
| `mfa.issuer` | `SecureVNC Share Proxy` | The name the authenticator app shows for the entry (1 to 64 characters, no colons) |

Changes apply at the next logon, without a restart.

### Setting up an app (first logon)

1. Log on with the Windows account as usual.
2. The page **Add this account to your app** shows a QR code, and below it the key in groups of four
   characters ("Can't scan? Enter this key in the app").
3. In **Microsoft Authenticator**: **+**, then **Other account (Google, Facebook, etc.)**, then
   scan the code. In **Google Authenticator**: **+**, then **Scan a QR code**. Any app that supports
   standard time-based codes will work.
4. Type the 6-digit code the app now shows and click **Continue**. This proves the app works. Only
   then is the account enrolled (audit event `mfa.enrolled`).

At every later logon, the page asks only for the **6-digit code from your authenticator app**.

### How codes are checked

- The codes follow RFC 6238: HMAC-SHA1, 6 digits and a new code every 30 seconds. These are the
  parameters that both Microsoft Authenticator and Google Authenticator support. Microsoft
  Authenticator ignores other algorithms and lengths, so one QR code works in either app.
- The code before and the code after the current one are also accepted, to allow for clock drift.
  Keep the phone and the proxy on network time.
- Each code works only once. A code that was already used, or an older one, is refused.
- A wrong code counts as a failed logon for lockout.
- Each account has a random 160-bit secret, stored DPAPI-protected (machine scope) in
  `Authenticators.json` and keyed by the account's SID. `bob`, `DOMAIN\bob` and `bob@domain`
  therefore share one enrolment.
- The QR code is generated on the proxy as an image. The secret is never sent to any other service.

### Lost or replaced phone

- **Admin site → Security → Authenticator apps → Reset** next to the account. To confirm, type your
  own Windows password. The account sets up a new app at its next logon. Logons already signed in
  are kept. The event is audited as `mfa.reset`.
- If the last admin is locked out, run this on the proxy computer from an elevated prompt (the
  running service picks up the change):

  ```powershell
  & "C:\Program Files\SecureVNC\ShareProxy\SecureVNCShareProxy.exe" --reset-authenticator "CONTOSO\alice"
  ```

---

## 7. The settings.json file

`C:\ProgramData\SecureVNC\ShareProxy\settings.json` holds every proxy-wide setting. The service
writes it with the defaults the first time it starts. Missing values take their defaults. Comments
(`//`) and trailing commas are accepted when the file is read.

**Edit it on the admin site's Settings page**, which checks the values, saves the file, applies
what it can at once, and records `admin.settings.changed` in the audit log. If you edit the file
by hand, restart the service afterwards.

| Applies at once | Needs a service restart |
| --- | --- |
| `banner`, `publicHostName`, `sessions`, `logon`, `fileTransfer`, `syslog`, `viewer`, `mfa`, `groups.membershipCheckHours`, `adminSite.allowedAddresses`, `tls12`, `tls12AllowedHosts` | `viewerPort`, `adminPort`, `channelPort`, the certificate thumbprints, the group names, `adminSite.listen`, `adminSite.certificateThumbprint` |

### The default file

```json
{
  "viewerPort": 443,
  "adminPort": 8443,
  "channelPort": 5700,
  "publicHostName": "",
  "viewerCertificateThumbprint": "",
  "channelCertificateThumbprint": "",
  "tls12": "Deny",
  "tls12AllowedHosts": [],
  "groups": {
    "users": "SecureVNC Shared Proxy Users",
    "admins": "SecureVNC Shared Proxy Admins",
    "auditors": "SecureVNC Auditors",
    "membershipCheckHours": 4
  },
  "adminSite": {
    "listen": "localhost",
    "allowedAddresses": [],
    "certificateThumbprint": ""
  },
  "mfa": {
    "requireForAdmins": true,
    "requireForUsers": false,
    "issuer": "SecureVNC Share Proxy"
  },
  "sessions": {
    "logonIdleMinutes": 15,
    "logonAbsoluteHours": 8,
    "idleTimeoutMinutes": 15,
    "maxDurationMinutes": 240,
    "requestTimeoutSeconds": 150,
    "longPollSeconds": 25,
    "reconnectGraceEnabled": false,
    "reconnectGraceSeconds": 20
  },
  "logon": {
    "lockoutFailures": 5,
    "lockoutMinutes": 15,
    "allowFormsLogon": true
  },
  "fileTransfer": {
    "maxFileMB": 500,
    "allowedExtensions": [".7z", ".zip", ".jpg", ".jpeg", ".png", ".pdf", ".txt", ".csv", ".log",
                          ".xls", ".xlsx", ".doc", ".docx", ".iso"],
    "allowEncryptedArchives": false,
    "scanTimeoutSeconds": 120,
    "blockOnScanError": true,
    "virusTotal": {
      "hashLookup": false,
      "uploadUnknown": false,
      "apiKeyProtected": "",
      "blockThreshold": 1,
      "uploadExcludedExtensions": []
    },
    "retentionMB": 2048
  },
  "syslog": {
    "server": ""
  },
  "viewer": {
    "watermark": false
  },
  "banner": ""
}
```

### Top level

| Key | Default | Meaning |
| --- | --- | --- |
| `viewerPort` | 443 | User site port (HTTPS and WebSocket) |
| `adminPort` | 8443 | Admin site port |
| `channelPort` | 5700 | Server channel port. The servers' `ShareProxyHosts` lines must use the same port |
| `publicHostName` | `""` | Host name used in share links. Empty means this computer's DNS name. Set it to the name users type, matching the certificate |
| `viewerCertificateThumbprint` | `""` | Certificate for the user site (and the admin site, see `adminSite`) from Local Computer\Personal. Empty means the self-signed "SecureVNC Share Proxy" certificate |
| `channelCertificateThumbprint` | `""` | Certificate shown to SecureVNC servers on 5700. Empty means the same one as the sites. **If it changes, every server's pinned thumbprint must change too** (use the server entry's "next thumbprint" for a rollover) |
| `tls12` | `"Deny"` | `"Deny"` (TLS 1.3 only) or `"Allow"`. Applies to the server channel only. The web sites are always TLS 1.3 |
| `tls12AllowedHosts` | `[]` | Server addresses (IP or CIDR, for example `"10.1.5.0/24"`) that may use TLS 1.2 while `tls12` is `"Allow"`. This is for servers on Windows 10 or Server 2019 and older |
| `banner` | `""` | Text on the logon page |

### `groups`

| Key | Default | Meaning |
| --- | --- | --- |
| `users` | `SecureVNC Shared Proxy Users` | Local group whose members may log on to the user site |
| `admins` | `SecureVNC Shared Proxy Admins` | Local group whose members may log on to the admin site |
| `auditors` | `SecureVNC Auditors` | Local group whose members get the Recordings Viewer |
| `membershipCheckHours` | 4 | How often, in hours, logged-on accounts are checked again (0 = only at logon; at most 720) |

### `adminSite`

| Key | Default | Meaning |
| --- | --- | --- |
| `listen` | `"localhost"` | `"localhost"` (this computer only), `"all"` (every interface), or one of this computer's IP addresses (that interface only) |
| `allowedAddresses` | `[]` | Browser addresses allowed on the admin site, as IP addresses or CIDR ranges, for example `["192.168.10.0/24"]`. Empty means any address that can reach the interface. Loopback is always allowed |
| `certificateThumbprint` | `""` | A certificate for the admin site only. When empty, the admin site uses the sites' certificate. The exception is `listen` `"localhost"` with a `viewerCertificateThumbprint` set: a CA certificate for the public name does not cover "localhost", so the admin site then uses the self-signed certificate, which names `localhost` and `127.0.0.1` |

To manage the proxy from an admin workstation, choose one of these:

- Keep `"localhost"` and use Remote Desktop to the proxy computer.
- Set `listen` to the proxy's LAN address, list the admin subnet in `allowedAddresses`, open 8443 in
  the firewall (`ADMIN_FIREWALL=1`), and browse to the proxy by a name its certificate covers.

### `mfa`

See [section 6](#6-one-time-codes-totp).

### `sessions`

| Key | Default | Meaning |
| --- | --- | --- |
| `logonIdleMinutes` | 15 | The proxy logon ends after this long without activity. A live session counts as activity |
| `logonAbsoluteHours` | 8 | The proxy logon ends after this long whatever happens |
| `idleTimeoutMinutes` | 15 | A session with no keyboard or mouse input for this long ends (0 = never) |
| `maxDurationMinutes` | 240 | The longest a session can last (a grant can set less) |
| `requestTimeoutSeconds` | 150 | How long a session request waits for the server (its logon, the console prompt, or signing in to Windows) |
| `longPollSeconds` | 25 | How long the proxy holds a server's POLL open before answering NONE |
| `reconnectGraceEnabled` | `false` | Keep a session for a while after its browser leaves (reload, dropped connection) |
| `reconnectGraceSeconds` | 20 | How long, from 1 to 900. A rejoin needs the same proxy logon and the same IP address |

### `logon`

| Key | Default | Meaning |
| --- | --- | --- |
| `lockoutFailures` | 5 | Failed logons (passwords or codes) before the lockout, per account SID and per address |
| `lockoutMinutes` | 15 | The window in which failures are counted, and how long the lockout lasts |
| `allowFormsLogon` | `true` | Offer the user name and password form besides Windows integrated sign-in |

### `fileTransfer`

| Key | Default | Meaning |
| --- | --- | --- |
| `maxFileMB` | 500 | Largest file (a server entry or grant can set less) |
| `allowedExtensions` | 14 types | The file types that may pass. A server entry can narrow the list, and so can the server itself |
| `allowEncryptedArchives` | `false` | Let password-protected archives through (they cannot be scanned) |
| `scanTimeoutSeconds` | 120 | Time allowed for the scans |
| `blockOnScanError` | `true` | On a scan error or timeout: block the file (true) or allow it and record an audit warning (false) |
| `retentionMB` | 2048 | The size of `FileTransfers\`. The oldest copies are removed first |
| `virusTotal.hashLookup` | `false` | Look up each file's SHA-256 (no content is sent) |
| `virusTotal.uploadUnknown` | `false` | Upload files VirusTotal does not know. **This sends the file's content to a third party** |
| `virusTotal.apiKeyProtected` | `""` | Set it through the **VirusTotal API key** box on the Settings page. It is stored DPAPI-encrypted and never shown |
| `virusTotal.blockThreshold` | 1 | Block the file when at least this many engines flag it |
| `virusTotal.uploadExcludedExtensions` | `[]` | Allowed types that are never uploaded (they still get the hash lookup) |

### `syslog` and `viewer`

| Key | Default | Meaning |
| --- | --- | --- |
| `syslog.server` | `""` | `host`, `host:port` or `[IPv6]:port`. Uses UDP, port 514 by default. Empty means off |
| `viewer.watermark` | `false` | Repeat the user name, their IP address and the date and time across the viewer |

### Values the Settings page refuses

- `tls12` other than `"Deny"` or `"Allow"`;
- a `tls12AllowedHosts` entry that is not an IP address or CIDR range;
- `sessions.reconnectGraceSeconds` outside 1 to 900;
- an `adminSite.listen` that is not `localhost`, `all` or one of this computer's addresses, or an
  `allowedAddresses` entry that is not an address or range;
- an `mfa.issuer` that is empty or longer than 64 characters;
- `groups.membershipCheckHours` outside 0 to 720;
- a `syslog.server` that is not a host or address with an optional port;
- a VirusTotal upload exclusion that is not an allowed file type.

---

## 8. Other files in the data folder

The data folder is `C:\ProgramData\SecureVNC\ShareProxy`, restricted to SYSTEM and Administrators.
Edit these files through the admin site; the service reloads them when they change.

| File or folder | Contents |
| --- | --- |
| `TrustedServers.json` | Approved servers: ID, display name, SHA-256 thumbprint (plus the next one for a rollover), enabled, link ID and whether the link is enabled, tags, allowed source ranges, session sharing, file overrides, notes, who approved it and when. Also the servers waiting for approval |
| `ServerAccess.json` | `defaults` (file transfer `off`, clipboard `off`, special keys on, 240 minutes) and the `grants`. Each grant has a principal (SID and name), servers or tags, modes, server logon methods, VNC options, saved credentials (DPAPI), bandwidth, session selection, audio, schedule (`Hours`: one 24-character string per day, using `C`, `V` and `-`) and expiry |
| `Authenticators.json` | TOTP enrolments by SID: account name, DPAPI-protected secret, last used step, enrolment time |
| `LastSeen.json` | The settings each server last reported, so the editors work while a server is offline |
| `history\` | The previous 20 versions of the two policy files |
| `logs\audit-YYYYMMDD.jsonl` | The audit log |
| `Staging\` | Files being scanned (temporary) |
| `FileTransfers\` | Read-only copies of transferred files with a `.log` each. **They may hold sensitive data** |
| `branding\logo.png`, `branding\user-agreement.txt` | Company logo and user agreement |

Back up `settings.json`, `TrustedServers.json`, `ServerAccess.json` and `Authenticators.json`
together. The DPAPI secrets in them can be read only on the same computer.

---

## 9. Command line

| Command | Use |
| --- | --- |
| `SecureVNCShareProxy.exe` | Run as the service (the MSI registers it) |
| `SecureVNCShareProxy.exe --data-dir <folder>` | Run in a console with another data folder (testing) |
| `SecureVNCShareProxy.exe --channel-port <n>` | Use another server channel port for this run |
| `SecureVNCShareProxy.exe --print-thumbprint` | Print the SHA-256 thumbprint servers must pin, then exit |
| `SecureVNCShareProxy.exe --reset-authenticator <DOMAIN\user>` | Remove an account's authenticator enrolment |

---

## 10. Audit events

| Area | Events |
| --- | --- |
| Logon | `logon.succeeded`, `logon.failed`, `logon.denied`, `logon.lockedOut`, `mfa.enrolled`, `mfa.reset`, `membership.checked` |
| Servers | `server.connected` (a warning if TLS 1.2 was used), `server.disconnected`, `server.rejected`, `server.options` |
| Sessions | `session.requested`, `session.accepted`, `session.denied`, `session.started`, `session.ended` (with the reason), `session.browserLeft`, `session.rejoined`, `stream.rejected` |
| Control and sharing | `control.requested`, `control.*`, `share.started`, `share.stopped`, `share.reattached` |
| Files | `file.*`, `file.blocked` |
| Recordings | `recordings.opened`, `recordings.session` |
| Admin | `admin.server.approved`, `admin.server.changed`, `admin.server.removed`, `admin.server.pendingRemoved`, `admin.server.disconnected`, `admin.server.link`, `admin.grant.saved`, `admin.grant.removed`, `admin.grant.credentials`, `admin.session.terminated`, `admin.session.viewOnly`, `admin.settings.changed`, `admin.reauth.failed` |

---

## 11. Troubleshooting

| Symptom | Check |
| --- | --- |
| A server never shows up | Can the server reach `proxy:5700`? Is the thumbprint after `=` the one on the Dashboard? Look at the server's log. On Windows 10 or Server 2019 the server needs `tls12` `"Allow"` and its address in `tls12AllowedHosts` |
| A server is stuck in "Waiting for approval" | It is not approved yet, or its certificate changed. Compare the thumbprint, then approve it (or set "Next certificate thumbprint" for a planned rollover) |
| The admin site cannot be reached from another computer | `adminSite.listen` is `localhost` by default. See [`adminSite`](#adminsite) |
| A certificate warning on `https://localhost:8443` | The admin site uses the self-signed certificate on localhost. Trust it on that computer, or set `adminSite.certificateThumbprint` |
| "Code not accepted" | Check the phone's clock (automatic time). A code works only once, so wait for the next one. After 5 failures the account is locked for 15 minutes |
| Lost phone | **Security → Reset**, or `--reset-authenticator` (see [section 6](#6-one-time-codes-totp)) |
| A reload asks for the logon again | The proxy logon has expired (15 min idle / 8 h). With reconnect grace off, the session itself ends when the page leaves |
| A session ended or turned view-only by itself | The audit log's `session.ended` reason: idle or maximum time, schedule, grant change, membership check, or admin action |
| A file is blocked | `file.blocked` in the audit log gives the reason: type, content signature, Defender, VirusTotal, size, or scan error |
| Port 443 is in use (IIS) | Set `viewerPort` (and the firewall rule), then restart the service |
