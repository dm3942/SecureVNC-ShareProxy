# SecureVNC Share Proxy

Installers and documentation for SecureVNC Share Proxy 1.5.1. SecureVNC Server 1.5.1. The source
is at <https://github.com/dm3942/SecureVNC-ShareProxy-Source>.

Share Proxy lets people use SecureVNC servers from a web browser without opening any inbound port
on those servers: each server connects out to the proxy. Read the [manual](MANUAL.md) for the
architecture, ports, features, the web interface, one-time codes and settings.json, and
[CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Downloads

| Installer | For | Size | SHA-256 |
| --- | --- | --- | --- |
| [SecureVNCShareProxy-1.5.1.0-x64.msi](installers/SecureVNCShareProxy-1.5.1.0-x64.msi) | Share Proxy service (Windows 11 / Server 2022+, x64) | 38.1 MB | `c1b73e7d1a725b4dea691f482efc47c6f8bd1d9ddc9a602fd78c232be1ab20bd` |
| [securevnc-1.5.1-setup-64bit.msi](installers/securevnc-1.5.1-setup-64bit.msi) | SecureVNC Server and Viewer, 64-bit | 3.1 MB | `195451df78f3e443f82ab6df4ab70381efc5ec003ac0444c0468e376588f1a95` |
| [securevnc-1.5.1-setup-32bit.msi](installers/securevnc-1.5.1-setup-32bit.msi) | SecureVNC Server and Viewer, 32-bit | 2.6 MB | `aa900487383023e31ccefe68d3bfe48ce4c20044505a994b5a647fd010440e25` |

Check a download in PowerShell: `Get-FileHash .\<file>.msi` and compare it with the table or
[SHA256SUMS.txt](SHA256SUMS.txt). The installers are not code-signed.

## Quick start

1. Install the Share Proxy MSI on the proxy computer and open `https://localhost:8443/admin/`.
2. Install the SecureVNC Server MSI on each computer to be reached, add accounts to
   "SecureVNC Users", and on its Share Proxy tab add `<proxy>:5700=<thumbprint from the Dashboard>`.
3. Approve the server on the admin site (Servers) and give users access (Access).

See [MANUAL.md](MANUAL.md) sections 2 and 3 for the details.