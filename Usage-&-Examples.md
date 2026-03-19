# Usage & Examples

> **Prefer a web interface?** Try it at [[gmr.thecasmas.com](https://gmr.thecasmas.com/)](https://gmr.thecasmas.com) — no installation needed.

The module exposes one function: `Get-MailRecords`, with the alias `GMR`.

---

## Basic Lookup

```powershell
Get-MailRecords -Domain facebook.com
GMR -Domain facebook.com
GMR -d facebook.com
```

Returns A, MX, NS, SPF, DMARC, and DKIM records for the domain.

---

## Interactive Prompt

Run without arguments to be prompted for a domain:

```powershell
GMR
```

---

## Subdomain Queries

**Query both the subdomain and the base domain:**

```powershell
GMR -Domain mail.facebook.com -Sub
GMR -d mail.facebook.com -s
```

Returns results for `mail.facebook.com` AND `facebook.com`.

**Query only the subdomain (skip base domain):**

```powershell
GMR -Domain mail.facebook.com -JustSub
GMR -d mail.facebook.com -js
```

---

## Explicit DKIM Selector

If you know the DKIM selector, provide it directly:

```powershell
Get-MailRecords -Domain facebook.com -Selector face
GMR -d facebook.com -sel face
```

If you don't provide a selector, common selectors are tried automatically. See [[auto-discovery](https://claude.ai/chat/95837843-f758-4c6a-8c1b-09e4711fbd3b#dkim-auto-discovery)](#dkim-auto-discovery) below.

---

## Custom DNS Server

Default DNS server is `8.8.8.8`. Override it with `-Server`:

```powershell
Get-MailRecords -Domain cnn.com -Server 1.1.1.1
GMR -d cnn.com -srv 1.1.1.1
```

---

## Record Types (TXT, CNAME, or Both)

By default, SPF, DMARC, and DKIM are queried as `TXT` records. Some providers use `CNAME` delegation.

```powershell
# Query CNAME records
GMR -d cnn.com -RecordType CNAME
GMR -d cnn.com -r CNAME

# Query both TXT and CNAME
GMR -d cnn.com -r BOTH
```

CNAME queries will follow the chain and return the final resolved TXT value.

---

## Custom DKIM Selector List

Override the default auto-discovery list with your own selectors:

```powershell
Get-MailRecords -Domain example.com -DkimSelectors @('acmecorp', 'mail2024')
GMR -d example.com -dkim @('acmecorp', 'mail2024')
```

---

## DKIM Auto-Discovery

When no `-Selector` is provided, the module automatically tries a built-in list of common selectors:

```
default, s, s1, s2, selector1, selector2, pps1, google,
everlytickey1, everlytickey2, eversrv, k1, mxvault, dkim,
mail, s1024, s2048, s4096
```

The first matching selector found is used and reported in the output.

---

## Pipeline Input

Check multiple domains in one command:

```powershell
"google.com", "microsoft.com", "amazon.com" | Get-MailRecords
```

---

## Export Results

See the [[Export & Bulk Usage](https://claude.ai/chat/Export-Bulk-Usage)](Export-Bulk-Usage) page for full details.

```powershell
# Export to CSV
GMR -d example.com -Export results.csv

# Bulk pipeline export to JSON
"google.com", "microsoft.com" | Get-MailRecords -Export output.json
```