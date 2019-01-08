<h1><a id="user-content-howtopfsenseipsecvpnradiustls" class="anchor" href="#howtopfsenseipsecvpnradiustls" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>HOWTO+pfSense+IPsecVPN+RADIUS+TLS</h1>
<p>This how-to aims to create an IPSec VPN for iPhone/iMac/MacBook(Pro) based on TLS authentication with a RADIUS backend server</p>
<h2>
<a id="user-content-on-the-pfsense-appliance" class="anchor" href="#on-the-pfsense-appliance" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>On the pfSense appliance</h2>
<h3>
<a id="user-content-1-certificate-manager" class="anchor" href="#1-certificate-manager" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Certificate Manager</h3>
<h4>
<a id="user-content-1-internal-root-ca" class="anchor" href="#1-internal-root-ca" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Internal Root CA</h4>
<p>First of all, you need to create an Internal Root CA on your pfSense appliance.</p>
<ul>
<li>To do it, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>CAs</strong> &gt; Click on <strong>Add</strong> button</li>
<li>In <em>Create / Edit CA</em> section, fill the following fields:
<ul>
<li>Give a <strong>descriptive Name</strong>, for example <code>My Own CA</code>
</li>
<li>Choose <strong>Create an Internal Certificate Authority</strong> method</li>
</ul>
</li>
<li>In <em>Internal Certificate Authority</em> section, fill the following fields:
<ul>
<li>Then, select <code>4096</code> in <strong>Key length (bits)</strong> field</li>
<li>In <strong>Digest Algorithm</strong>, choose <code>sha512</code>
</li>
<li>Let default value of <strong>Lifetime (days)</strong> to <code>3650</code>
</li>
<li>Choose your <strong>Country Code</strong>, for example <code>FR</code>
</li>
<li>Enter your <strong>State or Province</strong>, for example <code>Occitanie</code>
</li>
<li>Enter your <strong>City</strong>, for example <code>Toulouse</code>
</li>
<li>Enter your <strong>Organization name</strong>, for example <code>Mon Entreprise</code>
</li>
<li>Specify your <strong>Organizational Unit</strong>, for example <code>Network &amp; Security Unit</code>
</li>
<li>Fill an <strong>email address</strong>, for example <code>authority@monentreprise.fr</code>
</li>
<li>Finally, the last field but not the least, fill the <strong>Comman Name</strong>, for example <code>Mon Entreprise Root CA</code>
</li>
</ul>
</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
<h4>
<a id="user-content-2-clientserver-certificates" class="anchor" href="#2-clientserver-certificates" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Client/server certificates</h4>
<ul>
<li>Once Internal Root CA is created, we need to create some certificates</li>
</ul>
<h5>
<a id="user-content-1-ipsec-server-certificate" class="anchor" href="#1-ipsec-server-certificate" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. IPSec Server certificate</h5>
<ul>
<li>To create an IPSec certificate, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>Certificates</strong> &gt; Click on <strong>Add</strong> button</li>
<li>In <em>Add/Sign a New Certificate</em> section, fill the following fields:
<ul>
<li>Select <strong>Create an internal Certificate</strong> method</li>
<li>Give a <strong>Descriptive name</strong> like <code>IPSec VPN Server</code>
</li>
</ul>
</li>
<li>In <em>Internal Certificate</em> section, fill the following fields:
<ul>
<li>Select the internal root certificate authority create previously, for example <code>My Own CA</code>
</li>
<li>Select <code>4096</code> in <strong>Key length</strong> field</li>
<li>Select <code>sha512</code> in <strong>Digest Algorithm</strong>
</li>
<li>Change the default value of <strong>Lifetime (days)</strong> field to <code>365</code> for example
<ul>
<li>As you can see, <strong>Country code</strong>, <strong>State or Province</strong>, <strong>City</strong>, <strong>Organization</strong> and <strong>Email Address</strong> fields are automaticaly fill in. Don't modify those one</li>
</ul>
</li>
<li>Specify an <strong>Organization Unit</strong> if necessary, for example <strong>Network &amp; Security Unit</strong>
</li>
<li>Specify the <strong>Common Name</strong>, for example <code>vpn.monentreprise.fr</code> or public IP Address of your pfSense Appliance if you don't have an official FQDN.
<ul>
<li>Be careful, if you choose a FQDN, please verify the dns resolution to point to Public IP Address of your pfSense Appliance. It is recommanded to specify a FQDN than IP Address</li>
</ul>
</li>
</ul>
</li>
<li>In <em>Certificate Attributes</em> section, fill the following fields:
<ul>
<li>Select <code>Server Certificate</code> type</li>
<li>In <strong>Alternative Names</strong> field, you can specify an alternate name to contact your IPSec VPN, for example, in case of DNS issue, you can specify your Public IP Address directy by selecting <strong>IP address</strong> type and give this in <strong>Value</strong> field</li>
<li>By Clicking on the <strong>Add</strong> button, you add an other alternate name</li>
<li>It is recommanded to add the value of <code>Common Name</code> field in <strong>Alternative Names</strong>, for example if you entered <code>vpn.monentreprise.fr</code>, select <strong>FQDN or Hostname</strong> type and <code>vpn.monentreprise.fr</code> in the <strong>Value</strong> field</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h5>
<a id="user-content-2-ipsec-user-certificate" class="anchor" href="#2-ipsec-user-certificate" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. IPSec User certificate</h5>
<ul>
<li>To create an IPSec certificate, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>Certificates</strong> &gt; Click on <strong>Add</strong> button</li>
<li>In <em>Add/Sign a New Certificate</em> section, fill the following fields:
<ul>
<li>Select <strong>Create an internal Certificate</strong> method</li>
<li>Give a <strong>descriptive name</strong> like <code>IPSec VPN User</code>
</li>
</ul>
</li>
<li>In <em>Internal Certificate</em> section, fill the following fields:
<ul>
<li>Select the internal root certificate authority create previously, for example <code>My Own CA</code>
</li>
<li>Select <code>4096</code> in <strong>Key length</strong> field</li>
<li>Select <code>sha512</code> in <strong>Digest Algorithm</strong>
</li>
<li>Change the default value of <strong>Lifetime (days)</strong> field to <code>365</code> for example
<ul>
<li>As you can see, <strong>Country code</strong>, <strong>State or Province</strong>, <strong>City</strong>, <strong>Organization</strong> and <strong>Email Address</strong> fields are automaticaly fill in. Don't modify those one except <strong>Email Address</strong>. Change to the email addresse of the user who wants to connect to</li>
</ul>
</li>
<li>Specify an <strong>Organization Unit</strong> if necessary, for example <code>Network &amp; Security Unit</code>
</li>
<li>Specify the <strong>Common Name</strong>, for example <code>user1</code>
</li>
</ul>
</li>
<li>In <em>Certificate Attributes</em> section, fill the following fields:
<ul>
<li>Select <strong>User Certificate</strong> type</li>
<li>In <strong>Alternative Names</strong> field, choose <strong>FQDN or Hostname</strong> type, enter the same value of <code>Common Name</code> field</li>
<li>Add an other <strong>alternate nam</strong>e, choose <strong>email address</strong> type and enter the same value of <strong>Email Address</strong> field of <strong>Internal Certificate</strong> section</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h5>
<a id="user-content-3-radius-server-certificate" class="anchor" href="#3-radius-server-certificate" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. RADIUS Server certificate</h5>
<ul>
<li>To create an IPSec certificate, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>Certificates</strong> &gt; Click on <strong>Add</strong> button</li>
<li>In <em>Add/Sign a New Certificate</em> section, fill the following fields:
<ul>
<li>Select <strong>Create an internal Certificate</strong> method</li>
<li>Give a <strong>descriptive name</strong> like <code>RADIUS Server</code>
</li>
</ul>
</li>
<li>In <em>Internal Certificate</em> section, fill the following fields:
<ul>
<li>Select the internal root certificate authority create previously, for example <code>My Own CA</code>
</li>
<li>Select <code>4096</code> in <strong>Key length</strong> field</li>
<li>Select <code>sha512</code> in <strong>Digest Algorithm</strong>
</li>
<li>Change the default value of <strong>Lifetime (days)</strong> field to <code>365</code> for example
<ul>
<li>As you can see, <strong>Country code</strong>, <strong>State or Province</strong>, <strong>City</strong>, <strong>Organization</strong> and <strong>Email Address</strong> fields are automaticaly fill in. Don't modify those one except <strong>Email Address</strong>. Change to the email addresse of the user who wants to connect to</li>
</ul>
</li>
<li>Specify an <strong>Organization Unit</strong> if necessary, for example <code>Network &amp; Security Unit</code>
</li>
<li>Specify the <strong>Common Name</strong>, <code>radius.monentreprise.lan</code>
</li>
</ul>
</li>
<li>In <em>Certificate Attributes</em> section, fill the following fields:
<ul>
<li>Select <strong>Server Certificate</strong> type</li>
<li>In <strong>Alternative Names</strong> field, select <strong>IP address</strong> and enter the IP address of RADIUS server in <strong>value</strong> field</li>
<li>Click on the <strong>Add</strong> button, select <strong>FQDN or Hostname</strong> type and enter the same value of <strong>Common Name</strong> field of <strong>Internal Certificate</strong> Section in <strong>Value</strong> field</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h4>
<a id="user-content-3-export-certificates" class="anchor" href="#3-export-certificates" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. Export certificates</h4>
<ul>
<li>To configure communications between pfSense appliance, RADIUS server and Users, we need to export following certificates:</li>
<li>
<strong>Root CA</strong>: We need to install this on all components</li>
<li>
<strong>RADIUS Server</strong> : install private and public keys on the server</li>
<li>
<strong>Client's certificate</strong> : for each client, install private and public keys on each device used by the client</li>
<li>To export Root CA certificate, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>CAs</strong>
<ul>
<li>Identify the Root CA and click on <strong>Export CA</strong>. DO NOT EXPORT PRIVATE KEY</li>
</ul>
</li>
<li>To export RADIUS' server and user's certificate, go to <strong>System</strong> &gt; <strong>Cert. Manager</strong> &gt; <strong>Certificates</strong>
<ul>
<li>Identify RADIUS server and user certificate and click on <strong>Export Certificate</strong> and <strong>Export Key</strong> buttons</li>
</ul>
</li>
<li>Save them on your administration station. You will have 5 files:
<ul>
<li><code>Root CA.pem</code></li>
<li><code>RADIUS server.pem</code></li>
<li><code>RADIUS server.key</code></li>
<li><code>User.pem</code></li>
<li><code>User.key</code></li>
</ul>
</li>
</ul>
<h3>
<a id="user-content-2-radius-server" class="anchor" href="#2-radius-server" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. RADIUS Server</h3>
<ul>
<li>As we used RADIUS based authentication, we have to define it</li>
<li>To add a new RADIUS server, go to <strong>System</strong> &gt; <strong>User Manager</strong> &gt; <strong>Authentication Servers</strong> &gt; Click on <strong>Add</strong> button</li>
<li>In <em>Server Settings</em> section, fill the following fields:
<ul>
<li>Give a <strong>Descriptive name</strong> like <code>My RADIUS server</code>
</li>
<li>Select <strong>RADIUS</strong> type</li>
</ul>
</li>
<li>In <em>RADIUS Server Settings</em> section, fill the following fields:
<ul>
<li>Select <strong>MS-SHAPv2</strong> protocol</li>
<li>Specify an <strong>Hostname or IP address</strong>, for example <code>radius.monentreprise.lan</code>
</li>
<li>Enter a <strong>Shared Secret</strong>, for example <code>s3cr3p@$$w0rd</code>
</li>
<li>Select <strong>Authentication and Accounting</strong> services offered by the RADIUS server</li>
<li>Specify <code>1812</code> as <strong>Authentication port</strong>
</li>
<li>Specify <code>1813</code> as <strong>Accounting port</strong>
</li>
<li>Let the default value for <strong>Authentication Timeout</strong> to <code>5</code>
</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h3>
<a id="user-content-3-vpn-ipsec" class="anchor" href="#3-vpn-ipsec" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. VPN IPSec</h3>
<h4>
<a id="user-content-1-create-ipsec-vpn-phase-1" class="anchor" href="#1-create-ipsec-vpn-phase-1" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Create IPSec VPN Phase 1</h4>
<ul>
<li>To create the IPSec VPN, go to <strong>VPN</strong> &gt; <strong>IPsec</strong> &gt; Click on <strong>Add P1</strong> button</li>
<li>In <em>General Information</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Key Exchange version</strong>: <code>IKEv2</code>
</li>
<li>
<strong>Internet Protocol</strong>: <code>IPv4</code>
</li>
<li>
<strong>Interface</strong>: Select your Public interface, in common case select <code>WAN</code>
</li>
<li>
<strong>Description</strong>: Enter a descriptive name like <code>VPN IPSec</code>
</li>
</ul>
</li>
<li>In <em>Phase 1 Proposal (Authentication)</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Authentication Method</strong>: <code>EAP-RADIUS</code>
</li>
<li>
<strong>My identifier</strong>: <code>My IP address</code>
</li>
<li>
<strong>Peer identifier</strong>: <code>Any</code>
</li>
<li>
<strong>My Certificate</strong>: Select the <strong>IPSec VPN server</strong>, previously <code>IPSec VPN Server</code>
</li>
</ul>
</li>
<li>In <em>Phase 1 Proposal (Encryption Algorihm)</em>, fill the following fields by these values:
<ul>
<li>
<strong>Encryption Algorithm</strong>: <code>AES256-GCM</code> as <strong>Algorithm</strong>, <code>128 bits</code> as <strong>Key length</strong>, <code>SHA256</code> as <strong>Has</strong>, <code>20 (nist ecp384)</code> as <strong>DH Group</strong>
</li>
</ul>
</li>
<li>In <em>Advanced Options</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Disable rekey</strong>: <code>Checked</code>
</li>
<li>
<strong>Disable Reauth</strong>: <code>Not checked</code>
</li>
<li>
<strong>Responder Only</strong>: <code>Not checked</code>
</li>
<li>
<strong>MOBIKE</strong>: <code>Enable</code>
</li>
<li>
<strong>Split connections</strong>: <code>Not checked</code>
</li>
<li>
<strong>Dead Peer Detection</strong>: <code>Checked</code>
</li>
<li>
<strong>Delay</strong>: <code>10</code>
</li>
<li>
<strong>Max failures</strong>: <code>5</code>
</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h4>
<a id="user-content-2-create-ipsec-vpn-phase-2" class="anchor" href="#2-create-ipsec-vpn-phase-2" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Create IPSec VPN Phase 2</h4>
<ul>
<li>To add a phase 2 associated to the previous phase 1, go to <strong>VPN</strong> &gt; <strong>IPsec</strong> &gt; <strong>Tunnels</strong> &gt; Click on <strong>Show Phase 2 Entries</strong> &gt; Click on <strong>Add P2</strong> button</li>
<li>In <em>General Information</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Disabled</strong>: <code>Not checked</code>
</li>
<li>
<strong>Mode</strong>: <code>Tunnel IPv4</code>
</li>
<li>
<strong>Local Network</strong>: Select <code>Network</code> as <strong>Type</strong>, <code>0.0.0.0</code> as <strong>Address</strong>, select <code>0</code> as <strong>Netmask</strong>
</li>
<li>
<strong>NAT/BINAT translation</strong>: <code>None</code> as <strong>Type</strong>
</li>
<li>
<strong>Description</strong>: Give a description of this Phase 2</li>
</ul>
</li>
<li>In <em>Phase 2 Proposal (SA/Key Exchange)</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Protocol</strong>: <code>ESP</code>
</li>
<li>
<strong>Encryption Algorithms</strong>: Select only <code>AES256-GCM 128 bits</code>
</li>
<li>
<strong>Hash Algorithms</strong>: <code>SHA256</code>
</li>
<li>
<strong>PFS key group</strong>: <code>20 (nist ecp384)</code>
</li>
<li>
<strong>Lifetime</strong>: <code>3600</code>
</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong>
</li>
</ul>
<h4>
<a id="user-content-3-configure-mobile-clients" class="anchor" href="#3-configure-mobile-clients" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. Configure Mobile Clients</h4>
<ul>
<li>To configure mobile clients, go to <strong>VPN</strong> &gt; <strong>IPsec</strong> &gt; <strong>Mobile Clients</strong>
</li>
<li>In <em>Enable IPsec Mobile Client Support</em> section, fill the following fields by these values:
<ul>
<li>
<strong>IKE Extensions</strong>: <code>Checked</code>
</li>
</ul>
</li>
<li>In <em>Extended Authentication (Xauth)</em> section, fill the following fields by these values:
<ul>
<li>
<strong>User Authentication</strong>: Select the previous configured RADIUS server</li>
<li>
<strong>Group Authentication</strong>: Select <code>none</code>
</li>
</ul>
</li>
<li>In <em>Client Configuration (mode-cfg)</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Virtual Address Pool</strong>: Checked
<ul>
<li>Define a new network configuration for Virtual Address Pool</li>
</ul>
</li>
<li>
<strong>Virtual IPv6 Address Pool</strong>: <code>Not checked</code>
</li>
<li>
<strong>Network List</strong>: <code>Not checked</code>
</li>
<li>
<strong>Save Xauth Password</strong>: <code>Checked</code>
</li>
<li>
<strong>DNS Default Domain</strong>: <code>Checked</code>
<ul>
<li>Enter a domain name for <code>example monentreprise.lan</code>
</li>
</ul>
</li>
<li>
<strong>Split DNS</strong>: <code>Not checked</code>
</li>
<li>
<strong>DNS Servers</strong>: <code>Checked</code>
</li>
<li>
<strong>Server #1</strong>: Specify an internal DNS of your enterprise
<ul>
<li>If you need more than one server, fill the field named <strong>Server #</strong>. You can define up to 4 DNS servers</li>
</ul>
</li>
<li>
<strong>WINS Servers</strong>: <code>Not checked</code>
</li>
<li>
<strong>Phase2 PFS Group</strong>: <code>Not checked</code>
</li>
<li>
<strong>Login Banner</strong>: <code>Checked</code>
<ul>
<li>Enter a custom login message. For example, <code>Welcome to Monentreprise Network</code>
</li>
</ul>
</li>
</ul>
</li>
<li>Click on <strong>Save</strong> button</li>
</ul>
<h4>
<a id="user-content-4-configure-advanced-settings" class="anchor" href="#4-configure-advanced-settings" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4. configure advanced settings</h4>
<ul>
<li>To configure advanced settings, go to <strong>VPN</strong> &gt; <strong>IPsec</strong> &gt; <strong>Advanced Settings</strong>
</li>
<li>In <em>IPsec Logging Controls</em> section, I let the default value</li>
<li>In <em>Advanced IPsec Settings</em> section, fill the following fields by these values:
<ul>
<li>
<strong>Configure Unique IDs</strong>: <code>Yes</code>
</li>
<li>
<strong>IP Compression</strong>: <code>Not checked</code>
</li>
<li>
<strong>Strict interface binding</strong>: <code>Checked</code>
</li>
<li>
<strong>Unencrypted payloads in IKEv1 Main Mode</strong>: <code>Not checked</code>
</li>
<li>
<strong>Enable Maximum MSS</strong>: <code>Checked</code>
</li>
<li>
<strong>Maximum MSS</strong>: <code>1300</code>
</li>
<li>
<strong>Enable Cisco Extensions</strong>: <code>Checked</code>
</li>
<li>
<strong>Strict CRL Checking</strong>: <code>Checked</code>
</li>
<li>
<strong>Make before Break</strong>: <code>Not checked</code>
</li>
<li>
<strong>Auto-exclude LAN address</strong>: <code>Not checked</code>
</li>
<li>
<strong>Asynchronous Cryptography</strong>: <code>Checked</code>
</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
</ul>
<h2>
<a id="user-content-on-the-radius-server" class="anchor" href="#on-the-radius-server" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>On the RADIUS Server</h2>
<h3>
<a id="user-content-1-install-freeradius-server" class="anchor" href="#1-install-freeradius-server" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Install FreeRADIUS server</h3>
<ul>
<li>For my own RADIUS server, I install it on a <strong>CentOS 7</strong> server. I install the OS in <strong>minimal mode</strong> during the installation wizard.</li>
<li>To install RADIUS package, enter this command:
<ul>
<li><code>yum install install freeradius</code></li>
</ul>
</li>
</ul>
<h3>
<a id="user-content-2-configure-freeradius-server" class="anchor" href="#2-configure-freeradius-server" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Configure FreeRADIUS server</h3>
<ul>
<li>Once installed, it's time to configure it. Firstly, add the following lines at the bottom of this file <code>/etc/raddb/clients.conf</code>
</li>
</ul>
<pre><code>client &lt;IP Address of pfSense appliance&gt; {
  ipaddr = &lt;IP Address of pfSense appliance&gt;
  secret = &lt;The shared secret previously configured in pfSense appliance&gt;
  shortname = pfsense
  nastype = other
}
</code></pre>
<ul>
<li>Upload to the Radius server, RADIUS private &amp; public keys and the Root CA to the <code>/etc/raddb/certs</code> folder.</li>
<li>Create a DH file using the following command:
<ul>
<li><code>openssl dhparam -out /etc/raddb/certs/dh 2048</code></li>
</ul>
</li>
<li>Modify <code>/etc/raddb/mods-available/eap</code>:</li>
</ul>
<pre><code>eap {
  default_eap_type = ttls
  timer_expire = 60
  ignore_unknown_eap_types = no
  cisco_accounting_username_bug = no
  max_sessions = ${max_requests}
  tls-config tls-common {
    private_key_file = ${certdir}/&lt;RADIUS Server&gt;.key
    certificate_file = ${certdir}/&lt;RADIUS Server&gt;.crt/pem
    ca_file = ${cadir}/&lt;Root CA&gt;.pem
    dh_file = ${certdir}/dh
    random_file = /dev/urandom
    fragment_size = 1024
    include_length = yes
    check_crl = no
    ca_path = ${cadir}
    check_cert_issuer = "/C=&lt;Your Country Code&gt;/ST=&lt;Your State or Province&gt;/L=&lt;Your City&gt;/O=&lt;Your enterprise&gt;/emailAddress=&lt;Your CA email&gt;/CN=&lt;Your Root CA Common Name&gt;"
    check_cert_cn = %{User-Name}
    cipher_list = "DEFAULT"
    cipher_server_preference = no
    ecdh_curve = "prime256v1"
    cache {
      enable = no
      lifetime = 24
    }
  }
  tls {
    tls = tls-common
  }
  ttls {
    tls = tls-common
    default_eap_type = md5
    copy_request_to_tunnel = yes
    use_tunneled_reply = yes
    virtual_server = "inner-tunnel"
  }
}
</code></pre>
<ul>
<li>Modify <code>/etc/raddb/mods-config/files/authorize</code>
</li>
</ul>
<pre><code>&lt;CN_OF_VPN_USER&gt;  NAS-Port-Type == Virtual
  Auth-Type := EAP
</code></pre>
<ul>
<li>Modify <code>/etc/raddb/sites-available/default</code>
</li>
</ul>
<pre><code>server default {
  listen {
    type = auth
    ipaddr = &lt;IP ADDRESS OF RADIUS SERVER&gt;
    port = 0
    limit {
      max_connections = 16
      lifetime = 0
      idle_timeout = 30
    }
  }
  listen {
    ipaddr = &lt;IP ADDRESS OF RADIUS SERVER&gt;
    port = 0
    type = acct
    limit {}
  }
  authorize {
    filter_username
    preprocess
    eap {
      ok = return
    }
    files
    expiration
    logintime
  }
  authenticate {
    eap
  }
  preacct {
    preprocess
    acct_unique
    files
  }
  accounting {
    detail
    exec
    attr_filter.accounting_response
  }
  session { }
  post-auth {
    update {
      &amp;reply: += &amp;session-state:
    }
    exec
    update reply {
      Reply-Message += "%{TLS-Cert-Serial}"
      Reply-Message += "%{TLS-Cert-Expiration}"
      Reply-Message += "%{TLS-Cert-Subject}"
      Reply-Message += "%{TLS-Cert-Issuer}"
      Reply-Message += "%{TLS-Cert-Common-Name}"
      Reply-Message += "%{TLS-Cert-Subject-Alt-Name-Email}"
      Reply-Message += "%{TLS-Client-Cert-Serial}"
      Reply-Message += "%{TLS-Client-Cert-Expiration}"
      Reply-Message += "%{TLS-Client-Cert-Subject}"
      Reply-Message += "%{TLS-Client-Cert-Issuer}"
      Reply-Message += "%{TLS-Client-Cert-Common-Name}"
      Reply-Message += "%{TLS-Client-Cert-Subject-Alt-Name-Email}"
    }
    remove_reply_message_if_eap
    Post-Auth-Type REJECT {
      attr_filter.access_reject
      eap
      remove_reply_message_if_eap
    }
    Post-Auth-Type Challenge { }
  }
  pre-proxy { }
  post-proxy {
    eap
  }
}
</code></pre>
<h2>
<a id="user-content-on-the-imacmacbook" class="anchor" href="#on-the-imacmacbook" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>On the iMac/MacBook</h2>
<h3>
<a id="user-content-1-create-pfx-file" class="anchor" href="#1-create-pfx-file" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Create PFX file</h3>
<ul>
<li>It's necessary to protect user's private key in a secure container.</li>
<li>To achieve it, use openssl binary on the administration station to create this file</li>
<li>Go to the folder where private and public keys are saved and run the following command:
<ul>
<li><code>openssl pkcs12 -export -out &lt;vpn_user_common_name&gt;.pfx -inkey &lt;vpn_user_private_key&gt;.key -in &lt;vpn_user_public_key&gt;.crt -name "VPN User 1"</code></li>
</ul>
</li>
<li>The OpenSSL binary ask you to enter a passphrase, enter and remember it.</li>
</ul>
<h3>
<a id="user-content-2-apple-configurator" class="anchor" href="#2-apple-configurator" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Apple Configurator</h3>
<p>It is necessary to install Apple Configurator on an Apple device (iMac/MacBook).</p>
<h4>
<a id="user-content-1-install-apple-configurator" class="anchor" href="#1-install-apple-configurator" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Install Apple Configurator</h4>
<ul>
<li>To install it, go to <strong>Mac App Store</strong> &gt; Type <code>Apple Configurator</code> &gt; Click on <strong>Get</strong> button &gt; Click on <strong>Install App</strong> button</li>
</ul>
<h4>
<a id="user-content-2-create-a-profile" class="anchor" href="#2-create-a-profile" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. Create a profile</h4>
<ul>
<li>Create a new profile</li>
<li>In <em>General</em> section, fill the following fields:
<ul>
<li>
<strong>Name</strong>: <code>VPN IPsec</code>
</li>
<li>
<strong>Identifier</strong>: <code>VPNIPsecProfile</code>
</li>
<li>
<strong>Organization</strong>: <code>MonEntreprise</code>
</li>
<li>
<strong>Description</strong>: <code>VPN IPSec to MonEntreprise</code>
</li>
<li>
<strong>Consent Message</strong>: <code>Would you want to install VPNIPsecProfile profile on your Apple device</code>
</li>
<li>
<strong>Security</strong>: <code>Never</code>
</li>
<li>
<strong>Automatically Remove Profile</strong>: <code>Never</code>
</li>
</ul>
</li>
<li>In <em>Certificates</em> section, fill the following field:
<ul>
<li>Click on <strong>+</strong> button to add root CA of your enterprise</li>
<li>Name it, for example <code>MonEntrepriseRootCA</code>
</li>
<li>Click on <strong>+</strong> button again to add PFX file</li>
<li>Name it, for example <code>MonCertificatVPN</code>
</li>
<li>In password field, enter the passphrase defined previously</li>
</ul>
</li>
<li>In <em>VPN</em> section, fill the following field:
<ul>
<li>
<strong>Name</strong>: <em>MonVPNIPsec</em>
</li>
<li>
<strong>Connection type</strong>: <code>IKEv2</code>
</li>
<li>
<strong>Server</strong>: Public IP Address or Public FQDN of pfSense Appliance</li>
<li>
<strong>Remote identifier</strong>: Public IP Address or Public FQDN of pfSense Appliance</li>
<li>
<strong>Local identifier</strong>: &lt;COMMON_NAME_OF_VPN_USER_CERTIFICATE&gt;</li>
<li>
<strong>Machine Authentication</strong>: <code>Certificate</code>
</li>
<li>
<strong>Certificate type</strong>: <code>RSA</code>
</li>
<li>
<strong>Server Certificate Issuer Common Name</strong>: <code>MonEntrepriseRootCA</code>
</li>
<li>
<strong>Enable EAP</strong>: <code>Checked</code>
</li>
<li>
<strong>EAP Authentication</strong>: <code>Certificate</code>
</li>
<li>
<strong>Identity Certificate</strong>: Select VPN User's pfx file</li>
<li>
<strong>Dead Peer Detection Rate</strong>: <code>Medium</code>
</li>
<li>
<strong>Disable Redirects</strong>: <code>Not checked</code>
</li>
<li>
<strong>Disable Mobility and Multihoming</strong>: <code>Not checked</code>
</li>
<li>
<strong>Use IPv4/IPv6 Internal Subnet Attributes</strong>: <code>Checked</code>
</li>
<li>
<strong>Enable Perfect Forward Secrecy</strong>: <code>Checked</code>
</li>
<li>
<strong>Enable Certificate Revocation Check</strong>: <code>Checked</code>
</li>
<li>Click on <strong>IKE SA Params</strong>
<ul>
<li>
<strong>Encryption Algorithm</strong>: <code>AES-256-GCM</code>
</li>
<li>
<strong>Integrity Algorithm</strong>: <code>SHA2-384</code> (This will be disabled when you choose AES-256-GCM)</li>
<li>
<strong>Diffie-Hellman Group</strong>: <code>20</code>
</li>
<li>
<strong>Lifetime in Minutes</strong>: <code>480</code>
</li>
<li>
<strong>Proxy Setup</strong>: <code>None</code>
</li>
</ul>
</li>
<li>Click on <strong>Child SA Params</strong>
<ul>
<li>
<strong>Encryption Algorithm</strong>: <code>AES-256-GCM</code>
</li>
<li>
<strong>Integrity Algorithm</strong>: <code>SHA2-256</code> (This will be disabled when you choose AES-256-GCM)</li>
<li>
<strong>Diffie-Hellman Group</strong>: <code>20</code>
</li>
<li>
<strong>Lifetime in Minutes</strong>: <code>60</code>
</li>
<li>
<strong>Proxy Setup</strong>: <code>None</code>
</li>
</ul>
</li>
</ul>
</li>
<li>Save the profile File &gt; <strong>Save</strong>
</li>
<li>To add this profile on the iPhone/iPad, send this profile by e-mail</li>
<li>To add this profile on iMac/MacBook, double click on it.</li>
</ul>
<h2>
<a id="user-content-verifications--troubleshooting" class="anchor" href="#verifications--troubleshooting" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Verifications / Troubleshooting</h2>
<ul>
<li>On the Radius server, it is very simple to verify RADIUS status service by the following command:
<ul>
<li><code>systemctl status radiusd.service</code></li>
</ul>
</li>
</ul>
<pre><code>● radiusd.service - FreeRADIUS high performance RADIUS server.
  Loaded: loaded (/usr/lib/systemd/system/radiusd.service; enabled; vendor preset: disabled)
  Active: active (running) since lun. 2018-05-21 08:22:59 UTC; 8min ago
  Process: 26029 ExecStart=/usr/sbin/radiusd -d /etc/raddb (code=exited, status=0/SUCCESS)
  Process: 26025 ExecStartPre=/usr/sbin/radiusd -C (code=exited, status=0/SUCCESS)
  Process: 26023 ExecStartPre=/bin/chown -R radiusd.radiusd /var/run/radiusd (code=exited, status=0/SUCCESS)
  Main PID: 26033 (radiusd)
  CGroup: /system.slice/radiusd.service
           └─26033 /usr/sbin/radiusd -d /etc/raddb
mai 21 08:22:58 server.ibreizh.lan systemd[1]: Starting FreeRADIUS high performance RADIUS server....
mai 21 08:22:59 server.ibreizh.lan systemd[1]: Started FreeRADIUS high performance RADIUS server..
</code></pre>
<ul>
<li>You can check once a client is connected on the VPN by using this command:
<ul>
<li><code>tailf /var/log/radius/radius.log</code></li>
</ul>
</li>
</ul>
<pre><code>Mon May 21 08:31:11 2018 : Auth: (24) Login OK: [&lt;COMMON NAME OF VPN USER CERTIFICATE&gt;/&lt;via Auth-Type = eap&gt;] (from client &lt;shortname of pfSense appliance&gt; port 11 cli &lt;PUBLIC IP ADDRESS OF VPN USER&gt;[4500]) Your password is correct - access granted
</code></pre>
<ul>
<li>To have more detail, use the following command:
<ul>
<li><code>tailf /var/log/radius/radacct/&lt;IP ADDRESS OF PFSENSE APPLIANCE&gt;/detail-20180521</code></li>
</ul>
</li>
</ul>
<pre><code>Mon May 21 08:31:11 2018
  Acct-Status-Type = Start
  Acct-Session-Id = "1526331345-11"
  NAS-Port-Type = Virtual
  Service-Type = Framed-User
  NAS-Port = 11
  NAS-Port-Id = "con1"
  NAS-IP-Address = &lt;PUBLIC IP ADDRESS OF PFSENSE APPLIANCE&gt;
  Called-Station-Id = "&lt;PUBLIC IP ADDRESS OF PFSENSE APPLIANCE&gt;[4500]"
  Calling-Station-Id = "&lt;PUBLIC IP ADDRESS OF VPN USER&gt;[4500]"
  User-Name = "&lt;COMMON NAME OF VPN USER CERTIFICATE&gt;"
  Framed-IP-Address = &lt;IP ADDRESS OF VPN USER IN VIRTUAL POOL&gt;
  NAS-Identifier = "strongSwan"
  Event-Timestamp = "May 21 2018 08:31:11 UTC"
  Tmp-String-9 = "ai:"
  Acct-Unique-Session-Id = "bf27007d81162a0c013b43f31231e9a2"
  Timestamp = 1526891471
</code></pre>