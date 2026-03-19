<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Record Types Explained</h1>
<p><code>Get-MailRecords</code> queries six DNS record types relevant to email delivery and domain health. Here's what each one means and why it matters.</p>
<hr>
<h2>A Record</h2>
<p><strong>What it is:</strong> Maps a domain name to an IPv4 address.</p>
<p><strong>Why it matters:</strong> Confirms the domain resolves at all. If there's no A record, the domain may be parked, misconfigured, or not yet live.</p>
<p><strong>In the output:</strong></p>
<pre><code>A : True
</code></pre>
<hr>
<h2>MX Record (Mail Exchanger)</h2>
<p><strong>What it is:</strong> Specifies which mail servers accept email for the domain, and in what priority order (lower number = higher priority).</p>
<p><strong>Why it matters:</strong> Without a valid MX record, nobody can send email to that domain. Multiple MX records provide redundancy.</p>
<p><strong>Example output:</strong></p>
<pre><code>Name                  Preference TTL
----                  ---------- ---
aspmx.l.google.com             1 300
alt1.aspmx.l.google.com        5 300
</code></pre>
<hr>
<h2>NS Record (Name Server)</h2>
<p><strong>What it is:</strong> Identifies the authoritative DNS servers for the domain.</p>
<p><strong>Why it matters:</strong> Useful for confirming which DNS provider controls the domain's records — important when troubleshooting propagation issues or mismatched records.</p>
<blockquote>
<p><strong>Note:</strong> Only the first two NS results are returned.</p>
</blockquote>
<hr>
<h2>SPF Record (Sender Policy Framework)</h2>
<p><strong>What it is:</strong> A TXT record that lists which mail servers are authorized to send email on behalf of the domain.</p>
<p><strong>Why it matters:</strong> Receiving mail servers check SPF to detect spoofing. If your mail server isn't listed, messages may be rejected or marked as spam.</p>
<p><strong>Example:</strong></p>
<pre><code>v=spf1 include:_spf.google.com ~all
</code></pre>
<p><strong>Common mechanisms:</strong></p>

Mechanism | Meaning
-- | --
include:domain | Also allow servers authorized by this domain
ip4:x.x.x.x | Allow this specific IP
~all | Soft fail anything not listed (mark as spam)
-all | Hard fail anything not listed (reject)


<hr>
<h2>DKIM Record (DomainKeys Identified Mail)</h2>
<p><strong>What it is:</strong> A TXT record at <code>&lt;selector&gt;._domainkey.yourdomain.com</code> containing a public key used to verify a cryptographic signature added to outgoing mail.</p>
<p><strong>Why it matters:</strong> Proves the email was actually sent (and not modified) by an authorized sender. Required for strong DMARC alignment.</p>
<p><strong>Example:</strong></p>
<pre><code>v=DKIM1; k=rsa; p=MIGfMA0GCSq...
</code></pre>
<p><strong>Selectors:</strong> A domain can have multiple DKIM records, each identified by a "selector" (e.g., <code>selector1</code>, <code>google</code>, <code>default</code>). The selector used is embedded in the email header.</p>
<p><code>Get-MailRecords</code> auto-discovers the selector by trying a built-in list of common ones, or you can provide one explicitly with <code>-Selector</code>.</p>
<hr>
<h2>TXT vs CNAME</h2>
<p>Some providers (like Proofpoint or Mimecast) delegate SPF, DMARC, or DKIM via <strong>CNAME records</strong> instead of publishing TXT records directly. The CNAME points to the provider's infrastructure, which holds the actual TXT record.</p>
<p>Use <code>-RecordType CNAME</code> or <code>-RecordType BOTH</code> to check for this pattern. The module will follow the CNAME chain and return the resolved value.</p></body></html><!--EndFragment-->
</body>
</html>