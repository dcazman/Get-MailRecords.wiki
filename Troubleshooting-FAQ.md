# Troubleshooting & FAQ

---

## `dig` not found on Linux/macOS

**Error:**
```
Neither Resolve-DnsName nor dig is available.
```

**Fix:** Install `dig` via your package manager:

```bash
# Debian / Ubuntu
sudo apt install dnsutils

# RHEL / CentOS / Fedora
sudo yum install bind-utils

# macOS
brew install bind
```

---

## No DKIM record found

**Symptom:** `DKIM_TXT : False` even though DKIM is configured.

**Causes and fixes:**

1. **Unknown selector** — The domain uses a selector not in the default auto-discovery list. Find the selector in an email header (`DKIM-Signature: s=<selector>`), then:

```powershell
GMR -d example.com -sel yourselector
```

2. **Custom selector list** — Override the defaults entirely:

```powershell
GMR -d example.com -dkim @('proofpoint1', 'pphosted')
```

3. **CNAME delegation** — Some providers use CNAME records for DKIM:

```powershell
GMR -d example.com -r CNAME
GMR -d example.com -r BOTH
```

---

## Multi-part TLDs (.co.uk, .com.au, etc.)

**Symptom:** Querying `mail.example.co.uk` strips to `co.uk` instead of `example.co.uk`.

**Fix:** Use `-Sub` or `-JustSub` to prevent base domain extraction:

```powershell
GMR -d mail.example.co.uk -js   # Query mail.example.co.uk only
GMR -d mail.example.co.uk -s    # Query both mail.example.co.uk and example.co.uk
```

The module handles common multi-part TLD cases automatically, but complex or regional TLDs may need this override.

---

## Results differ from other tools

**Cause:** DNS propagation — different resolvers may have cached different values.

**Fix:** Try specifying a different DNS server:

```powershell
GMR -d example.com -srv 1.1.1.1   # Cloudflare
GMR -d example.com -srv 9.9.9.9   # Quad9
GMR -d example.com -srv 8.8.8.8   # Google (default)
```

To query the domain's own authoritative nameservers, look up the NS record first and use one of those IPs as `-Server`.

---

## SPF record not found

**Symptom:** `SPF_TXT : False`

**Possible causes:**
- The domain intentionally has no SPF (common for domains that don't send mail)
- SPF is delegated via CNAME — try `-r CNAME`
- The TXT record exists but doesn't start with `v=spf1` (malformed)

---

## No MX records found

**Symptom:** Warning: `No MX records found for domain: example.com`

**Possible causes:**
- The domain doesn't accept email (intentional)
- Mail is handled at the subdomain level — try querying the subdomain directly with `-js`
- DNS propagation delay after a recent change

---

## Export file not created

**Symptom:** No file appears after using `-Export`.

**Checks:**
- Verify you have write permissions to the current directory
- Run `Get-Location` to confirm where you expect the file to be saved
- For auto-named files (`-Export CSV`), the filename will be printed in green when the export succeeds

---

## Pipeline input not working from CSV

**Symptom:** `Import-Csv domains.csv | Get-MailRecords` throws errors.

**Fix:** The CSV must have a column named exactly `Domain` (capital D):

```csv
Domain
google.com
example.com
```

Column names are case-insensitive in PowerShell, but the column must exist and map to the `-Domain` parameter.

---

## Getting Help

```powershell
Get-Help Get-MailRecords -Full
Get-Help Get-MailRecords -Examples
```

Or open an issue: [[github.com/dcazman/Get-MailRecords/issues](https://github.com/dcazman/Get-MailRecords/issues)](https://github.com/dcazman/Get-MailRecords/issues)