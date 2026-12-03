# SecureVNC Share Proxy

Installers and documentation for SecureVNC Share Proxy 1.5.1. SecureVNC Server 1.6.0. The source
is at <https://github.com/dm3942/SecureVNC-ShareProxy-Source>.

Share Proxy lets people use SecureVNC servers from a web browser without opening any inbound port
on those servers: each server connects out to the proxy. Read the [manual](MANUAL.md) for the
architecture, ports, features, the web interface, one-time codes and settings.json, and
[CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Downloads

| Installer | For | Size | SHA-256 |
| --- | --- | --- | --- |
| [SecureVNCShareProxy-1.5.1.0-x64.msi](installers/SecureVNCShareProxy-1.5.1.0-x64.msi) | Share Proxy service (Windows 11 / Server 2022+, x64) | 38.1 MB | `fddb14a32a0c9a934f6aec04b619ab3420df0a5f55fd039c2d5ad87c3ac2c03b` |
| [securevnc-1.6.0-setup-64bit.msi](installers/securevnc-1.6.0-setup-64bit.msi) | SecureVNC Server and Viewer, 64-bit | 3.7 MB | `84b9811d8a9cf4cd5f86d9d30b517572af0f0936ec1522140c31765ce20dbf03` |
| [securevnc-1.6.0-setup-32bit.msi](installers/securevnc-1.6.0-setup-32bit.msi) | SecureVNC Server and Viewer, 32-bit | 3.2 MB | `449fa9f5020c5d4ddc60b6a61b616d5371e075d63e65b5bbb1a8b9bbb7213bbf` |

Check a download in PowerShell: `Get-FileHash .\<file>.msi` and compare it with the table or
[SHA256SUMS.txt](SHA256SUMS.txt). The installers are not code-signed.

## Quick start

1. Install the Share Proxy MSI on the proxy computer and open `https://localhost:8443/admin/`.
2. Install the SecureVNC Server MSI on each computer to be reached, add accounts to
   "SecureVNC Users", and on its Share Proxy tab add `<proxy>:5700=<thumbprint from the Dashboard>`.
3. Approve the server on the admin site (Servers) and give users access (Access).

See [MANUAL.md](MANUAL.md) sections 2 and 3 for the details.