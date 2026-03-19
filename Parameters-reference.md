<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Parameters Reference</h1>
<p>All parameters and their aliases for <code>Get-MailRecords</code> / <code>GMR</code>.</p>
<hr>
<h2>Quick Reference</h2>

Parameter | Alias | Type | Default | Description
-- | -- | -- | -- | --
-Domain | -d | String | (required) | Domain, email address, or URL to query
-Sub | -s | Switch | Off | Query both the subdomain and its base domain
-JustSub | -js | Switch | Off | Query only the subdomain, skip base domain
-Selector | -sel | String | (auto) | Explicit DKIM selector to use
-DkimSelectors | -dkim | String[] | (built-in list) | Override the auto-discovery selector list
-RecordType | -r | String | TXT | Record type: TXT, CNAME, or BOTH
-Server | -srv | String | 8.8.8.8 | DNS server to query
-Export | -e | String | (none) | Export results to CSV or JSON


<p>Auto-generated filenames follow the format: <code>MailRecords_YYYYMMDD_HHMM.csv</code></p>
<hr>
<h2>Pipeline Support</h2>
<p><code>-Domain</code> accepts pipeline input by value and by property name, making it easy to feed from CSV imports or arrays:</p>
<pre><code class="language-powershell">"google.com", "amazon.com" | Get-MailRecords
Import-Csv domains.csv | Get-MailRecords
</code></pre></body></html><!--EndFragment-->
</body>
</html>