# SecureVNC Share Proxy

Installers and documentation for SecureVNC Share Proxy 1.7.0. SecureVNC Server 1.7.0. The source
is at <https://github.com/dm3942/SecureVNC-ShareProxy-Source>.

Share Proxy lets people use SecureVNC servers from a web browser without opening any inbound port
on those servers: each server connects out to the proxy. Read the [manual](MANUAL.md) for the
architecture, ports, features, the web interface, one-time codes and settings.json, and
[CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Downloads

| Installer | For | Size | SHA-256 |
| --- | --- | --- | --- |
| [SecureVNCShareProxy-1.7.0.0-x64.msi](installers/SecureVNCShareProxy-1.7.0.0-x64.msi) | Share Proxy service (Windows 11 / Server 2022+, x64) | 38.2 MB | `d70fed8fc25f340d56443d4bf5a2d3b75f05b2bd6a7c1906c09209d3775a962e` |
| [securevnc-1.7.0-setup-64bit.msi](installers/securevnc-1.7.0-setup-64bit.msi) | SecureVNC Server and Viewer, 64-bit | 3.7 MB | `73b83008239dbe32a326d599c8eda46d249588af596b894b4da2cecb57b08e11` |
| [securevnc-1.7.0-setup-32bit.msi](installers/securevnc-1.7.0-setup-32bit.msi) | SecureVNC Server and Viewer, 32-bit | 3.2 MB | `e7586b455a653e247c9314e682fcf94769ebfd21752f9d7861c5beaf487f3667` |

Check a download in PowerShell: `Get-FileHash .\<file>.msi` and compare it with the table or
[SHA256SUMS.txt](SHA256SUMS.txt). The installers are not code-signed.

## Quick start

1. Install the Share Proxy MSI on the proxy computer and open `https://localhost:8443/admin/`.
2. Install the SecureVNC Server MSI on each computer to be reached, add accounts to
   "SecureVNC Users", and on its Share Proxy tab add `<proxy>:5700=<thumbprint from the Dashboard>`.
3. Approve the server on the admin site (Servers) and give users access (Access).

See [MANUAL.md](MANUAL.md) sections 2 and 3 for the details.