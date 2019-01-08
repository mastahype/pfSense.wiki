<a id="user-content-howtopfsensednstls" class="anchor" href="#howtopfsensednstls" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>HOWTO+pfSense+DNS+TLS</h1>
<p>This how-to aims to configure DNS over TLS</p>
<h2>
<a id="user-content-1-general-setup" class="anchor" href="#1-general-setup" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. General setup</h2>
<p>First of all, you need to configure CloudFare DNS to forward DNS queries from pfSense</p>
<ul>
<li>To do it, go to <strong>System</strong> &gt; <strong>General Setup</strong>
</li>
<li>In <em>DNS Server Settings</em> section, fill the following fields:
<ul>
<li>
<strong>DNS Servers</strong>
<ul>
<li>
<strong>Address</strong>: 1.0.0.1: Click on <strong>+ Add DNS Server</strong> to add the first CloudFare DNS server</li>
<li>
<strong>Gateway</strong>: Select the correct gateway if you have multiple WAN connection</li>
</ul>
</li>
<li>
<strong>Add DNS Server</strong>: Click on <strong>+ Add DNS Server</strong> to add the second CloudFare DNS server
<ul>
<li>
<strong>Address</strong>: 1.1.1.1</li>
<li>
<strong>Gateway</strong>: Select the correct gateway if you have multiple WAN connection</li>
</ul>
</li>
<li>
<strong>DNS Servers</strong>: Click on <strong>+ Add DNS Server</strong> to add the first Quad9 DNS servers
<ul>
<li>
<strong>Address</strong>: 9.9.9.9</li>
<li>
<strong>Gateway</strong>: Select the correct gateway if you have multiple WAN connection</li>
</ul>
</li>
<li>
<strong>Add DNS Server</strong>: Click on <strong>+ Add DNS Server</strong> to add the second Quad9 DNS servers
<ul>
<li>
<strong>Address</strong>: 149.112.112.112</li>
<li>
<strong>Gateway</strong>: Select the correct gateway if you have multiple WAN connection</li>
</ul>
</li>
</ul>
</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
<h2>
<a id="user-content-2-dns-resolver-setup" class="anchor" href="#2-dns-resolver-setup" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. DNS Resolver setup</h2>
<p>Once Quad9 and CloudFare DNS are set up in General Setup, you need to configure unbound also known as DNS Resolver on the pfSense Appliance</p>
<ul>
<li>To do it, go to <strong>Services</strong> &gt; <strong>DNS Resolver</strong> &gt; <strong>General Settings</strong>
</li>
<li>In <em>General DNS Resolver Options</em> section, fill the following fields:
<ul>
<li>
<strong>Enable</strong>: <code>Checked</code>
</li>
<li>
<strong>Listen Port</strong>: Let default value <code>53</code>
</li>
<li>**Network Interfaces:
<ul>
<li>Select <code>Localhost</code>
</li>
<li>Select another interface accessible from our <code>LAN</code>
</li>
</ul>
</li>
<li>
<strong>Outgoing Network Interfaces</strong>:
<ul>
<li>Select <code>WAN</code> interface</li>
<li>If you have an internal DNS server and have some alias object with internal FQDN, you have to define another outgoing network interface in order to join your internal DNS server.</li>
</ul>
</li>
<li>
<strong>System Domain Local Zone Type</strong>: Select <code>Transparent</code>
</li>
<li>
<strong>DNSSEC</strong>: <code>Checked</code>
</li>
<li>
<strong>DNS Query Forwarding</strong>: <code>Checked</code>
</li>
<li>
<strong>Use SSL/TLS for outgoing DNS Queries to Forwarding Servers</strong>: <code>Checked</code>
</li>
<li>
<strong>DHCP Registration</strong>: <code>Not checked</code> (because I don't use internal DHCP service)</li>
<li>
<strong>Static DHCP</strong>: <code>Not checked</code> (because I don't use internal DHCP service)</li>
<li>
<strong>OpenVPN Clients</strong>: <code>Not checked</code>
</li>
<li>
<strong>Display Custom Options</strong>: Click on the <code>Gear</code>
</li>
<li>
<strong>Custom option</strong>:
<ul>
<li>If you used my previous tutorial, you can remove the following custom options:</li>
</ul>
</li>
</ul>
</li>
</ul>
<pre><code>server:
forward-zone:
name: "."
forward-ssl-upstream: yes
forward-addr: 1.1.1.1@853
forward-addr: 1.0.0.1@853
forward-addr: 9.9.9.9@853
forward-addr: 149.112.112.112@853
</code></pre>
<ul>
<li>To validate, click on <strong>Save</strong> button</li>
<li>In <em>Host Overrides</em> section, I don't configure it</li>
<li>In <em>Domain Overrides</em> section, if you configure another outgoing network interface to join your internal DNS server, add direct and reverse lookup zone and specify IP address of your internal DNS server. To achieve it, just click on <code>+ Add</code> button. Once all fields are filled, click on <strong>Save</strong> button.</li>
<li>Now go to <strong>Service</strong> &gt; <strong>DNS Resolver</strong> &gt; <strong>Advanced Settings</strong>
</li>
<li>In <em>Advanced Resolver Options</em>, fill the following fields:
<ul>
<li>
<strong>Hide Identity</strong>: <code>Checked</code>
</li>
<li>
<strong>Hide Version</strong>: <code>Checked</code>
</li>
<li>
<strong>Prefetch Support</strong>: <code>Not checked</code>
</li>
<li>
<strong>Prefetch DNS Key Support</strong>: <code>Not checked</code>
</li>
<li>
<strong>Harden DNSSEC Data</strong>: <code>Checked</code>
</li>
<li>
<strong>Serve Expired</strong>: <code>Checked</code>
</li>
<li>
<strong>Message Cache Size</strong>: Select <code>4 MB</code>
</li>
<li>
<strong>Outgoing TCP Buffers</strong>: Select <code>10</code>
</li>
<li>
<strong>Incoming TCP Buffers</strong>: Select <code>10</code>
</li>
<li>
<strong>EDNS Buffer Size</strong>: Select <code>4096</code>
</li>
<li>
<strong>Number of Queries per Thread</strong>: Select <code>512</code>
</li>
<li>
<strong>Jostle Timeout</strong>: Select <code>200</code>
</li>
<li>
<strong>Maximum TTL for RRsets and Messages</strong>: Enter <code>86400</code>
</li>
<li>
<strong>Minimum TTL for RRsets and Messages</strong>: Enter <code>0</code>
</li>
<li>
<strong>TTL for Host Cache Entries</strong>:  Select <code>15 minutes</code>
</li>
<li>
<strong>Number of Hosts to Cache</strong>: Select <code>10000</code>
</li>
<li>
<strong>Unwanted Reply Threshold</strong>: Select <code>Disabled</code>
</li>
<li>
<strong>Log Level</strong>: Select <code>Level 1: Basic operational information</code>
</li>
<li>
<strong>Disabled Auto-added Access Control</strong>: <code>Not checked</code>
</li>
<li>
<strong>Disabled Auto-added Host Entries</strong>: <code>Not checked</code>
</li>
<li>
<strong>Experimental Bit 0x20 Support</strong>: <code>Not checked</code>
</li>
</ul>
</li>
<li>To validate, click on <strong>Save</strong> button</li>
<li>I don't configure Access Lists because I don't check the following parameter <code>Disable Auto-added Access Control</code>. If you checked this, you have to manually configure access list to prevent unsolicited clients to request your DNS Resolver service</li>
</ul>
<h2>
<a id="user-content-3-verifications--troubleshooting" class="anchor" href="#3-verifications--troubleshooting" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. Verifications / Troubleshooting</h2>
<p>You can perform some verifications to confirm all DNS requests are sent by TLS protocol.
The best way to do it is Packet Capture</p>
<ul>
<li>To do it, go to <strong>Diagnostics</strong> &gt; <strong>Packet Capture</strong>
</li>
<li>In <em>Packet Capture Options</em> section, fill the following fields:
<ul>
<li>
<strong>Interface</strong>: Select <code>WAN</code>
</li>
<li>
<strong>Promiscuous</strong>: <code>Not checked</code>
</li>
<li>
<strong>Address Family</strong>: Select <code>Any</code>
</li>
<li>
<strong>Protocol</strong>: Select <code>Any</code>
</li>
<li>
<strong>Host Address</strong>: Leave empty</li>
<li>
<strong>Port</strong>: Leave empty</li>
<li>
<strong>Packet Length</strong>: Let the default value to <code>0</code>
</li>
<li>
<strong>Count</strong>: Enter <code>0</code>
</li>
<li>
<strong>Level of detail</strong>: Let the default value to <code>0</code>
</li>
<li>
<strong>Reverse DNS Lookup</strong>: <code>Not checked</code>
Once all parameters are set, click on <strong>Start</strong> button</li>
</ul>
</li>
<li>From a client laptop:
<ul>
<li>Open your favorite web browser and navigate on few sites.</li>
</ul>
</li>
<li>Back to the pfSense:
<ul>
<li>Click on <strong>Stop</strong> button.</li>
<li>To view the packet capture from Wireshark, download it via <strong>Download</strong> button.</li>
</ul>
</li>
<li>In <em>Wireshark</em>, go to <strong>Statistics</strong> &gt; <strong>Conversation</strong>
<ul>
<li>Normally, you don't have anymore UDP flow on port 53 (UDP tab)</li>
<li>In TCP tab, you can see
<ul>
<li>Your WAN IP address as source</li>
<li>CloudFare or Quad9 DNS servers as destination</li>
<li>853 as TCP destination port.</li>
</ul>
</li>
</ul>
</li>
</ul>