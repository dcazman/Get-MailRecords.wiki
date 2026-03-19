<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Get-MailRecords</h1>
<p>A PowerShell module for performing comprehensive DNS mail record lookups. Query <strong>A, MX, NS, SPF, DMARC, and DKIM</strong> records for any domain, email address, or URL — from a single command.</p>
<h2>Why Use It?</h2>
<p>Troubleshooting mail delivery issues usually means juggling multiple tools and manual DNS queries. Get-MailRecords consolidates everything into one command with consistent, structured output you can export and script against.</p>
<ul>
<li>✅ Single command for all mail-related DNS records</li>
<li>✅ Works on <strong>Windows, Linux, and macOS</strong></li>
<li>✅ Supports pipeline input for <strong>bulk domain checks</strong></li>
<li>✅ Export results to <strong>CSV or JSON</strong></li>
<li>✅ Auto-discovers DKIM selectors when you don't know them</li>
<li>✅ Query TXT, CNAME, or both record types</li>
</ul>
<h2>Try It Online</h2>
<p>Don't want to install anything? Use the web interface:</p>
<p><strong><a href="https://gmr.thecasmas.com/">gmr.thecasmas.com</a></strong></p>
<hr>
<h2>Quick Start</h2>
<pre><code class="language-powershell"># Install from PowerShell Gallery
Install-Module -Name Get-MailRecords

# Look up mail records for a domain
Get-MailRecords -Domain example.com

# Short alias works too
GMR -d example.com
</code></pre>
<h2>Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/Installation">Installation</a></li>
<li><a href="https://claude.ai/chat/Usage-Examples">Usage &amp; Examples</a></li>
<li><a href="https://claude.ai/chat/Parameters-Reference">Parameters Reference</a></li>
<li><a href="https://claude.ai/chat/Record-Types-Explained">Record Types Explained</a></li>
<li><a href="https://claude.ai/chat/Export-Bulk-Usage">Export &amp; Bulk Usage</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting-FAQ">Troubleshooting &amp; FAQ</a></li>
</ul>
<h2>Requirements</h2>

Requirement | Details
-- | --
PowerShell | 5.1 or later
Windows | Resolve-DnsName (built-in)
Linux / macOS | dig (install bind-utils or dnsutils)


<h2>Source</h2>
<p><a href="https://github.com/dcazman/Get-MailRecords">github.com/dcazman/Get-MailRecords</a></p></body></html><!--EndFragment-->
</body>
</html># Get-MailRecords

A PowerShell module for performing comprehensive DNS mail record lookups. Query **A, MX, NS, SPF, DMARC, and DKIM** records for any domain, email address, or URL — from a single command.

## Why Use It?

Troubleshooting mail delivery issues usually means juggling multiple tools and manual DNS queries. Get-MailRecords consolidates everything into one command with consistent, structured output you can export and script against.

- ✅ Single command for all mail-related DNS records
- ✅ Works on **Windows, Linux, and macOS**
- ✅ Supports pipeline input for **bulk domain checks**
- ✅ Export results to **CSV or JSON**
- ✅ Auto-discovers DKIM selectors when you don't know them
- ✅ Query TXT, CNAME, or both record types

## Try It Online

Don't want to install anything? Use the web interface:

**[[gmr.thecasmas.com](https://gmr.thecasmas.com/)](https://gmr.thecasmas.com)**

---

## Quick Start

```powershell
# Install from PowerShell Gallery
Install-Module -Name Get-MailRecords

# Look up mail records for a domain
Get-MailRecords -Domain example.com

# Short alias works too
GMR -d example.com
```

## Pages

- [[Installation](https://claude.ai/chat/Installation)](Installation)
- [[Usage & Examples](https://claude.ai/chat/Usage-Examples)](Usage-Examples)
- [[Parameters Reference](https://claude.ai/chat/Parameters-Reference)](Parameters-Reference)
- [[Record Types Explained](https://claude.ai/chat/Record-Types-Explained)](Record-Types-Explained)
- [[Export & Bulk Usage](https://claude.ai/chat/Export-Bulk-Usage)](Export-Bulk-Usage)
- [[Troubleshooting & FAQ](https://claude.ai/chat/Troubleshooting-FAQ)](Troubleshooting-FAQ)

## Requirements

| Requirement | Details |
|---|---|
| PowerShell | 5.1 or later |
| Windows | `Resolve-DnsName` (built-in) |
| Linux / macOS | `dig` (install `bind-utils` or `dnsutils`) |

## Source

[[github.com/dcazman/Get-MailRecords](https://github.com/dcazman/Get-MailRecords)](https://github.com/dcazman/Get-MailRecords)