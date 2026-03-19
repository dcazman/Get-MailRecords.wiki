# Installation

## Requirements

- **PowerShell 5.1** or later (Windows PowerShell or PowerShell 7+)
- **Windows**: `Resolve-DnsName` is built-in — no extra tools needed
- **Linux / macOS**: `dig` is required as a fallback

### Installing dig on Linux/macOS

```bash
# Debian / Ubuntu
sudo apt install dnsutils

# RHEL / CentOS / Fedora
sudo yum install bind-utils

# macOS (Homebrew)
brew install bind
```

---

## Install from PowerShell Gallery

```powershell
Install-Module -Name Get-MailRecords
```

If prompted about an untrusted repository, type `Y` to confirm.

---

## Manual Install

1. Download or clone the repo:

```powershell
git clone https://github.com/dcazman/Get-MailRecords.git
```

2. Copy `Get-MailRecords.psm1` to a folder in your `$PSModulePath`:

```powershell
# Example: current user's module directory
$dest = "$HOME\Documents\PowerShell\Modules\Get-MailRecords"
New-Item -ItemType Directory -Path $dest -Force
Copy-Item .\Get-MailRecords.psm1 $dest
```

3. Import the module:

```powershell
Import-Module Get-MailRecords
```

---

## Verify Installation

```powershell
Get-Command -Module Get-MailRecords
```

You should see `Get-MailRecords` listed. The alias `GMR` will also be available.

```powershell
GMR -d example.com
```

---

## Updating

```powershell
Update-Module -Name Get-MailRecords
```

---

## Notes

- The module auto-detects whether to use `Resolve-DnsName` (Windows) or `dig` (Linux/macOS)
- If neither is available, an error will be thrown with instructions on installing `dig`