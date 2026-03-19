<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Export &amp; Bulk Usage</h1>
<p><code>Get-MailRecords</code> supports pipeline input and file export, making it easy to audit large lists of domains.</p>
<hr>
<h2>Exporting Results</h2>
<p>Use the <code>-Export</code> (alias <code>-e</code>) parameter to save results to CSV or JSON.</p>
<h3>Specify a filename</h3>
<pre><code class="language-powershell">GMR -d example.com -Export results.csv
GMR -d example.com -Export output.json
</code></pre>
<h3>Auto-generate a timestamped filename</h3>
<p>Pass just the format (<code>CSV</code> or <code>JSON</code>) and the module generates a filename automatically:</p>
<pre><code class="language-powershell">GMR -d example.com -Export CSV
# Saves to: MailRecords_20240315_1430.csv

GMR -d example.com -Export JSON
# Saves to: MailRecords_20240315_1430.json
</code></pre>
<p>Files are saved to the <strong>current working directory</strong>.</p>
<hr>
<h2>Bulk Domain Checks via Pipeline</h2>
<h3>Inline array</h3>
<pre><code class="language-powershell">"google.com", "microsoft.com", "amazon.com" | Get-MailRecords
</code></pre>
<h3>Pipeline with export</h3>
<pre><code class="language-powershell">"google.com", "microsoft.com", "amazon.com" | Get-MailRecords -Export results.csv
</code></pre>
<hr>
<h2>Bulk Import from CSV</h2>
<p>If you have a list of domains in a CSV file, pipe it directly into the module.</p>
<h3>CSV format</h3>
<p>Your CSV needs a <code>Domain</code> column (matching the parameter name):</p>
<pre><code class="language-csv">Domain
google.com
microsoft.com
amazon.com
</code></pre>
<h3>Import and run</h3>
<pre><code class="language-powershell">Import-Csv domains.csv | Get-MailRecords
</code></pre>
<h3>Import and export results</h3>
<pre><code class="language-powershell">Import-Csv domains.csv | Get-MailRecords -Export audit_results.csv
</code></pre>
<hr>
<h2>Working with Output Objects</h2>
<p>Results are <code>PSCustomObject</code> instances, so you can filter, sort, and manipulate them with standard PowerShell:</p>
<pre><code class="language-powershell"># Find domains with no SPF record
"google.com", "notconfigured.example" | Get-MailRecords | Where-Object { -not $_.SPF_TXT }

# Check only DMARC policy
"google.com", "microsoft.com" | Get-MailRecords | Select-Object DOMAIN, DMARC_TXT

# Sort by domain name
Import-Csv domains.csv | Get-MailRecords | Sort-Object DOMAIN
</code></pre>
<hr>
<h2>Output Object Properties</h2>

Property | Description
-- | --
A | Boolean — does an A record exist?
MX | Formatted MX record table
SPF_TXT / SPF_CNAME | SPF record value (or False)
DMARC_TXT / DMARC_CNAME | DMARC record value (or False)
DKIM_TXT / DKIM_CNAME | DKIM record value (or False)
SELECTOR | DKIM selector used
DOMAIN | Normalized domain that was queried
RECORDTYPE | Record type queried (TXT or CNAME)
SERVER | DNS server used
NS_First2 | First two NS records


<blockquote>
<p>When <code>-RecordType BOTH</code> is used, two result objects are returned per domain — one for TXT and one for CNAME.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>