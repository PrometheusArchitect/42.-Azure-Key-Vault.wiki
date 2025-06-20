
<hr>
<h3>🔒 <strong>Azure Data Encryption – Summary</strong></h3>
<p><strong>1. Encryption Types:</strong></p>

Type | Description
-- | --
At rest | Protects stored data (disks, blobs, databases, etc.)
In transit | Protects data as it moves over networks


<hr>
<p><strong>2. Encryption at Rest:</strong></p>
<ul>
<li>
<p><strong>Azure Storage encryption (automatic)</strong> – Uses <strong>AES-256</strong></p>
</li>
<li>
<p><strong>Azure Disk Encryption</strong> – Uses <strong>BitLocker</strong> (Windows) or <strong>dm-crypt</strong> (Linux)</p>
</li>
<li>
<p><strong>SQL Database encryption</strong> – <strong>Transparent Data Encryption (TDE)</strong></p>
</li>
<li>
<p><strong>Customer-managed keys (CMK)</strong> – You control the encryption keys via <strong>Azure Key Vault</strong></p>
</li>
</ul>
<hr>
<p><strong>3. Encryption in Transit:</strong></p>
<ul>
<li>
<p>Uses <strong>TLS (Transport Layer Security)</strong></p>
</li>
<li>
<p>Encrypts data between users/services and Azure</p>
</li>
</ul>
<hr>
<p><strong>4. Key Management Options:</strong></p>
<ul>
<li>
<p><strong>Microsoft-managed keys</strong> (default)</p>
</li>
<li>
<p><strong>Customer-managed keys</strong> (for more control)</p>
</li>
<li>
<p><strong>Customer-supplied keys</strong> (bring your own keys - BYOK)</p>
</li>
</ul>
<hr>
