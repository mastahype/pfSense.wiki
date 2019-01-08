<h1><a id="user-content-howtopfsensepfblockerng" class="anchor" href="#howtopfsensepfblockerng" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>HOWTO+pfSense+pfBlockerNG</h1>
<p>This how-to aims to install and configure pfblockerNG package</p>
<h2>
<a id="user-content-1-package-manager" class="anchor" href="#1-package-manager" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. Package Manager</h2>
<p>First of all, you need to install the package on pfSense appliance</p>
<ul>
<li>To do it, go to <strong>System</strong> &gt; <strong>Package Manager</strong> &gt; <strong>Available Packages</strong>
</li>
<li>In <em>Search</em> section, fill the following fields:
<ul>
<li>
<strong>Search terms</strong>: Type <code>pfBlockerNG</code>
</li>
<li>Click on <strong>Search</strong> button</li>
</ul>
</li>
<li>In <em>Packages</em> section, the pfBlockerNG will be appear
<ul>
<li>Click on <strong>+ Install</strong> and then on <strong>Confirm</strong> buttons to launch installation</li>
<li>Once installation is completed, pfBlockerNG appears in <strong>System</strong> &gt; <strong>Package Manager</strong> &gt; <strong>Installed Packages</strong>
</li>
</ul>
</li>
</ul>
<h2>
<a id="user-content-2-general-settings" class="anchor" href="#2-general-settings" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. General settings</h2>
<p>Before configure DNSBL, IPv4 blacklist or reputation, it is necessary to configure general settings.</p>
<ul>
<li>To do it, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>General</strong>
</li>
<li>In <em>General Settings</em> section, fill the following fields:
<ul>
<li>
<strong>Enable pfBlockerNG</strong>: <code>Checked</code>
</li>
<li>
<strong>Keep Settings</strong>: <code>Checked</code>
</li>
<li>
<strong>Cron Settings</strong>: Select <code>Every hour</code>, select <code>0</code> as <strong>minute</strong>, <strong>hour</strong> and <strong>Daily/Weekly</strong>
</li>
<li>
<strong>De-Duplication</strong>: <code>Checked</code>
</li>
<li>
<strong>Suppression</strong>: <code>Not checked</code>
</li>
<li>
<strong>Global Logging</strong>: <code>Not checked</code>
</li>
<li>
<strong>MaxMind Localized Language</strong>: Select <code>English</code>
</li>
<li>
<strong>Disable MaxMind Updates</strong>: <code>Not checked</code>
</li>
<li>
<strong>Download Failure Threshold</strong>: Select <code>3</code>
</li>
<li>
<strong>Logfile Size</strong>: Select <code>20000</code>
</li>
</ul>
</li>
<li>In <em>Interface/Rules Configuration</em> section, fill the following fields:
<ul>
<li>
<strong>Inbound Firewall Rules</strong>: Select <code>WAN</code> and <code>Block</code>
</li>
<li>
<strong>Outbound Firewall Rules</strong>: Select <code>LAN</code> and <code>Reject</code>
<ul>
<li>If you have more than one internal interfaces, press CTRL or CMD (for Mac users) and click on interfaces</li>
</ul>
</li>
<li>
<strong>OpenVPN Interface</strong>: <code>checked</code>
</li>
<li>
<strong>IPSec Interface</strong>: <code>checked</code>
</li>
<li>
<strong>Floating Rules</strong>: <code>checked</code>
</li>
<li>
<strong>Rule Order</strong>: Select <code>| pfB_Block/Reject | All other Rules | (original format)</code>
</li>
<li>
<strong>Auto Rule Suffix</strong>: Select <code>Null (no suffix)</code>
</li>
<li>
<strong>Kill States</strong>: <code>Not checked</code>
</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
</li>
</ul>
<h2>
<a id="user-content-3-reputation" class="anchor" href="#3-reputation" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. Reputation</h2>
<p>TODO</p>
<h2>
<a id="user-content-4-ipv4" class="anchor" href="#4-ipv4" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4. IPv4</h2>
<p>TODO</p>
<h2>
<a id="user-content-5-ipv6" class="anchor" href="#5-ipv6" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>5. IPv6</h2>
<p>TODO</p>
<h2>
<a id="user-content-6-dnsbl" class="anchor" href="#6-dnsbl" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>6. DNSBL</h2>
<ul>
<li>To configure DNSBL, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>DNSBL</strong> &gt; <strong>DNSBL</strong>
<ul>
<li>In <em>DNSBL</em> section, fill the following fields:
<ul>
<li>
<strong>Enable DNSBL</strong>: <code>Checked</code>
</li>
<li>
<strong>Enable TLD</strong>: <code>Not checked</code>
</li>
<li>
<strong>DNSBL Virtual IP</strong>: Enter an IP address is not in our internal networks, like <code>10.66.66.66</code>
</li>
<li>
<strong>DNSBL Listening Port</strong>: Enter <code>8081</code>
</li>
<li>
<strong>DNSBL SSL Listening Port</strong>: Enter <code>8443</code>
</li>
<li>
<strong>DNSBL Listening Interface</strong>: Select <code>LAN</code> or another internal interface</li>
<li>
<strong>DNSBL Firewall Rule</strong>: <code>Checked</code>
<ul>
<li>If you have several internal interfaces, press CTRL or CMD (for Mac users) and click on interface</li>
</ul>
</li>
</ul>
</li>
<li>In <em>DNSBL IP Firewall Rule Settings</em> section, fill the following fields:
<ul>
<li>
<strong>List Action</strong>: Select <code>Deny Both</code>
</li>
<li>
<strong>Enable Logging</strong>: Select <code>Enable</code>
</li>
</ul>
</li>
<li>In <em>Advanced Inbound Firewall Rule Settings</em>, I don't change anything</li>
<li>In <em>Advanced Outbound Firewall Rule Settings</em>, I don't change anything</li>
<li>In <em>Alexa Whitelist</em>, I don't change anything</li>
<li>In <em>Custom Domain Whitelist</em>,
<ul>
<li>I recommand to use <strong>+</strong> button in <strong>Alert</strong> tab to add custom domains to the whitelist. In fact, pfBlockerNG package uses DNS resolution to find CNAME associated to the domain you want to whitelist</li>
<li>To begin, enter the following whitelist domains:
<ul>
<li>`.twitter.com</li>
<li><code>.twitter.com</code></li>
<li><code>.play.google.com</code></li>
<li><code>.drive.google.com</code></li>
<li><code>.accounts.google.com</code></li>
<li><code>.www.google.com</code></li>
<li><code>.github.com</code></li>
<li><code>.www.netflix.com</code></li>
<li><code>.www.geo.netflix.com # CNAME for (www.netflix.com)</code></li>
<li><code>.www.eu-west-1.prodaa.netflix.com # CNAME for (www.netflix.com)</code></li>
<li><code>.outlook.live.com</code></li>
<li><code>.edge-live.outlook.office.com # CNAME for (outlook.live.com)</code></li>
<li><code>.outlook.ha-live.office365.com # CNAME for (outlook.live.com)</code></li>
<li><code>.outlook.ha.office365.com # CNAME for (outlook.live.com)</code></li>
<li><code>.outlook.ms-acdc.office.com # CNAME for (outlook.live.com)</code></li>
<li><code>.amazonaws.com</code></li>
<li><code>.login.live.com</code></li>
<li><code>.login.msa.akadns6.net # CNAME for (login.live.com)</code></li>
<li><code>.ipv4.login.msa.akadns6.net # CNAME for (login.live.com)</code></li>
<li><code>.mail.google.com</code></li>
<li><code>.googlemail.l.google.com # CNAME for (mail.google.com)</code></li>
<li><code>.pbs.twimg.com</code></li>
<li><code>.wildcard.twimg.com # CNAME for (pbs.twimg.com)</code></li>
<li><code>.sites.google.com</code></li>
<li><code>.www3.l.google.com # CNAME for (sites.google.com)</code></li>
<li><code>.docs.google.com</code></li>
<li><code>.mobile.free.fr</code></li>
<li><code>cs9.wac.phicdn.net</code></li>
<li><code>.www.instagram.com</code></li>
<li><code>.z-p15-instagram.c10r.facebook.com # CNAME for (www.instagram.com)</code></li>
<li><code>.graph.instagram.com</code></li>
<li><code>.instagram.c10r.facebook.com # CNAME for (graph.instagram.com)</code></li>
<li><code>.plus.google.com</code></li>
<li><code>.samsungcloudsolution.net</code></li>
<li><code>.samsungelectronics.com</code></li>
<li><code>.icloud.com</code></li>
<li><code>.microsoft.com</code></li>
<li><code>.windows.com</code></li>
<li><code>.skype.com</code></li>
<li><code>.googleusercontent.com</code></li>
<li><code>.oneclient.sfx.ms</code></li>
<li><code>.sonyentertainmentnetwork.com</code></li>
<li><code>.osint.bambenekconsulting.com</code></li>
<li><code>.logging.apache.org</code></li>
<li><code>.t.co</code></li>
<li><code>evintl-ocsp.verisign.com</code></li>
<li><code>evsecure-ocsp.verisign.com</code></li>
<li><code>.amazonaws.com</code></li>
<li><code>.symcb.com</code></li>
<li><code>.symcd.com</code></li>
<li><code>.digicert.com</code></li>
</ul>
</li>
</ul>
</li>
<li>In <em>TLD Exclusion List</em>, I don't change anything</li>
<li>In <em>TLD Blacklist</em>, I don't change anything</li>
<li>In <em>TLD Whitelist</em>, I don't change anything</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
</li>
<li>To configure DNSBL feeds, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>DNSBL</strong> &gt; <strong>DNSBL Feeds</strong>
<ul>
<li>Click on <strong>+ Add</strong> button</li>
<li>In <em>DNSBL Feeds</em> section, fill the following fields:
<ul>
<li>
<strong>DNS GROUP Name</strong>: Enter <code>DNSBlockListGroup</code>
</li>
<li>
<strong>Description</strong>: Enter <code>DNS Block list</code>
</li>
<li>
<strong>DNSBL</strong>: Select <code>Auto</code> and <code>ON</code>, enter the full URL and give a name associated to this one
<ul>
<li>Name: <code>BBcan177Domains</code>, URL: <code>https://gist.githubusercontent.com/BBcan177/4a8bf37c131be4803cb2/raw/be5fddb116667699c246df97b79e1032ab71bb1c/MS-2</code>;</li>
<li>Name: <code>BBcan177Threats</code>, URL: <code>https://gist.githubusercontent.com/BBcan177/bf29d47ea04391cb3eb0/raw/b344ebc9475acdea1fae38a12c4ea9332838a184/MS-1</code>;</li>
<li>Name: <code>YoYo</code>, URL: <code>http://pgl.yoyo.org/adservers/serverlist.php?hostformat=hosts&amp;amp;mimetype=plaintext</code>;</li>
<li>Name: <code>SWC</code>, URL: <code>http://someonewhocares.org/hosts/hosts</code>;</li>
<li>Name: <code>Adaway</code>, URL: <code>https://adaway.org/hosts.txt</code>;</li>
<li>Name: <code>AdBlockPlus</code>, URL: <code>https://gist.githubusercontent.com/BBcan177/b96dd281c5acd5327825a22c63f9f9c9/raw/94c1585a189347e35c0070a9e4de76fde2adb271/liste_fr.txt</code>;</li>
<li>Name: <code>MalwareJustDomains</code>, URL: <code>http://mirror1.malwaredomains.com/files/justdomains</code>;</li>
<li>Name: <code>MicrosoftDomains</code>, URL: <code>https://jasonhill.co.uk/pfsense/microsoft_domains.txt</code>;</li>
<li>Name: <code>YouTubeVideoAds</code>, URL: <code>https://jasonhill.co.uk/pfsense/ytadblock.txt</code>;</li>
<li>Name: <code>MalwareImmortalDomains</code>, URL: <code>http://mirror1.malwaredomains.com/files/immortal_domains.txt</code>;</li>
<li>Name: <code>MalwareHosts</code>, URL: <code>http://www.malwaredomainlist.com/hostslist/hosts.txt</code>;</li>
<li>Name: <code>Malvertising</code>, URL: <code>https://s3.amazonaws.com/lists.disconnect.me/simple_malvertising.txt</code>;</li>
<li>Name: <code>hpHostsAds</code>, URL: <code>http://jasonhill.co.uk/pfsense/ad_servers_dnsbl.txt</code>;</li>
<li>Name: <code>Cameleon</code>, URL: <code>http://sysctl.org/cameleon/hosts</code>;</li>
<li>Name: <code>RansomwareDomainBlocklist</code>, URL: <code>https://ransomwaretracker.abuse.ch/downloads/RW_DOMBL.txt</code>;</li>
<li>Name: <code>Cryptolocker</code>, URL: <code>http://osint.bambenekconsulting.com/feeds/c2-dommasterlist.txt</code>;</li>
<li>Name: <code>DNSBLMalicious</code>, URL: <code>http://winhelp2002.mvps.org/hosts.txt</code>;</li>
<li>Name: <code>OpenFish</code>, URL: <code>https://www.openphish.com/feed.txt</code>;</li>
<li>Name: <code>Phishtank</code>, URL: <code>http://data.phishtank.com/data/online-valid.csv</code>;</li>
<li>Name: <code>MoneroMiner</code>, URL: <code>https://raw.githubusercontent.com/Hestat/minerchk/master/minerlist-all.txt </code>;</li>
<li>Name: <code>spam404</code>, URL: <code>https://raw.githubusercontent.com/Dawsey21/Lists/master/main-blacklist.txt</code>;</li>
<li>Name: <code>Malc0de</code>, URL: <code>https://malc0de.com/bl/BOOT</code>;</li>
<li>Name: <code>AbuseCh</code>, URL: <code>https://zeustracker.abuse.ch/blocklist.php?download=domainblocklist</code>;</li>
<li>Name: <code>StevenBlack</code>, URL: <code>https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts</code>;</li>
<li>Name: <code>DisconnectTracking</code>, URL: <code>https://s3.amazonaws.com/lists.disconnect.me/simple_tracking.txt</code>;</li>
<li>Name: <code>DisconnectAds</code>, URL: <code>https://s3.amazonaws.com/lists.disconnect.me/simple_ad.txt</code>;</li>
<li>Name: <code>CoinlistBrowser</code>, URL: <code>https://raw.githubusercontent.com/ZeroDot1/CoinBlockerLists/master/hosts_browser</code>;</li>
<li>Name: <code>Princeton</code>, URL: <code>https://gist.githubusercontent.com/BBcan177/b6df57cef74e28d90acf1eec93d62d3b/raw/f0996cf5248657ada2adb396f3636be8716b99eb/MS-4</code>;</li>
<li>Name: <code>ISClow</code>, URL: <code>https://isc.sans.edu/feeds/suspiciousdomains_Low.txt</code>;</li>
<li>Name: <code>DShieldMedium</code>, URL: <code>https://dshield.org/feeds/suspiciousdomains_Medium.txt</code>;</li>
<li>Name: <code>DShieldHigh</code>, URL: <code>https://dshield.org/feeds/suspiciousdomains_High.txt</code>;</li>
<li>Name: <code>WindowsTelemetry</code>, URL: <code>https://raw.githubusercontent.com/WindowsLies/BlockWindows/master/hostslist</code>;</li>
<li>Name: <code>Quidsup</code>, URL: <code>https://raw.githubusercontent.com/quidsup/notrack/master/trackers.txt</code>;</li>
<li>Name: <code>AdGuardDNS</code>, URL: <code>https://v.firebog.net/hosts/AdguardDNS.txt</code>;</li>
<li>Name: <code>HostsFile</code>, URL: <code>https://hosts-file.net/ad_servers.txt</code>;</li>
<li>Name: <code>CoinlistHost</code>, URL: <code>https://raw.githubusercontent.com/ZeroDot1/CoinBlockerLists/master/hosts</code>;</li>
<li>Name: <code>AirelleHrsk</code>, URL: <code>https://v.firebog.net/hosts/Airelle-hrsk.txt</code>;</li>
<li>Name: <code>PrigentMalware</code>, URL: <code>https://v.firebog.net/hosts/Prigent-Malware.txt</code>;</li>
<li>Name: <code>PrigentPhishing</code>, URL: <code>https://v.firebog.net/hosts/Prigent-Phishing.txt</code>;</li>
<li>Name: <code>ShallaMal</code>, URL: <code>https://v.firebog.net/hosts/Shalla-mal.txt</code>;</li>
<li>Name: <code>ISCmedium</code>, URL: <code>https://isc.sans.edu/feeds/suspiciousdomains_Medium.txt</code>;</li>
<li>Name: <code>ISChigh</code>, URL: <code>https://isc.sans.edu/feeds/suspiciousdomains_High.txt</code>;</li>
<li>Name: <code>StevenBlackAds</code>, URL: <code>https://raw.githubusercontent.com/StevenBlack/hosts/master/data/UncheckyAds/hosts</code>;</li>
<li>Name: <code>HostsFileExp</code>, URL: <code>https://hosts-file.net/exp.txt</code>;</li>
<li>Name: <code>HostsFileEmd</code>, URL: <code>https://hosts-file.net/emd.txt</code>;</li>
<li>Name: <code>HostsFilePsh</code>, URL: <code>https://hosts-file.net/psh.txt</code>;</li>
<li>Name: <code>HostsFileGrm</code>, URL: <code>https://hosts-file.net/grm.txt</code>;</li>
<li>Name: <code>StevenBlackKAdHosts</code>, URL: <code>https://raw.githubusercontent.com/StevenBlack/hosts/master/data/KADhosts/hosts</code>;</li>
<li>Name: <code>StevenBlackSpam</code>, URL: <code>https://raw.githubusercontent.com/StevenBlack/hosts/master/data/add.Spam/hosts</code>;</li>
<li>Name: <code>W3KBL</code>, URL: <code>https://v.firebog.net/hosts/static/w3kbl.txt</code>;</li>
<li>Name: <code>BillStearns</code>, URL: <code>https://v.firebog.net/hosts/BillStearns.txt</code>;</li>
<li>Name: <code>Spammers</code>, URL: <code>https://raw.githubusercontent.com/piwik/referrer-spam-blacklist/master/spammers.txt</code>;</li>
<li>Name: <code>Dawsey21</code>, URL: <code>https://raw.githubusercontent.com/Dawsey21/Lists/master/main-blacklist.txt</code>;</li>
<li>Name: <code>Vokins</code>, URL: <code>https://raw.githubusercontent.com/vokins/yhosts/master/hosts</code>;</li>
<li>Name: <code>AirelleTrc</code>, URL: <code>https://v.firebog.net/hosts/Airelle-trc.txt</code>;</li>
<li>Name: <code>PrigentAds</code>, URL: <code>https://v.firebog.net/hosts/Prigent-Ads.txt</code>;</li>
<li>Name: <code>StevenBlackHosts</code>, URL: <code>https://raw.githubusercontent.com/StevenBlack/hosts/master/data/add.2o7Net/hosts</code>;</li>
<li>Name: <code>ChefKoch1</code>, URL: <code>https://gist.githubusercontent.com/CHEF-KOCH/080efada22b9659ef61241029122873b/raw/7f9bd984d3c46b3dba2de7606da579bc0ac6780c/Canvas%2520Font%2520Fingerprinting%2520pages%2520%255B2017%2520Edition%255D</code>;</li>
<li>Name: <code>ChefKoch2</code>, URL: <code>https://gist.githubusercontent.com/CHEF-KOCH/5a7b1593d1880f906b12a3c87cee4500/raw/3ba028508feb2ef67a3d7ab75f428fd284223e8b/WebRTC%2520tracking%2520list%2520%255B2017%2520Edition%255D.txt</code>;</li>
<li>Name: <code>SamsungSmart</code>, URL: <code>https://v.firebog.net/hosts/static/SamsungSmart.txt</code>;</li>
<li>Name: <code>EasyPrivacy2</code>, URL: <code>https://v.firebog.net/hosts/Easyprivacy.txt</code>;</li>
<li>Name: <code>GiftCardKiller</code>, URL: <code>https://raw.githubusercontent.com/TakoYachty/Gift-Card-Killer/master/giftcardkiller.txt</code>;</li>
</ul>
</li>
<li>
<strong>List Action</strong>: Select <code>Unbound</code>
</li>
<li>
<strong>Update Frequency</strong>: Select <code>Once a day</code>
</li>
<li>
<strong>Weekly (Day of Week)</strong>: Select <code>Monday</code>
</li>
<li>
<strong>Enable Alexa Whitelist</strong>: <code>Not checked</code>
</li>
</ul>
</li>
<li>In <em>Custom Block List</em> section, I don't change anything</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
</li>
<li>To configure DNSBL feeds, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>DNSBL</strong> &gt; <strong>DNSBL EasyList</strong>
<ul>
<li>In <em>DNSBL - EasyList</em> section, fill the following fields:
<ul>
<li>
<strong>DNS GROUP Name</strong>: Enter <code>EasyList</code>
</li>
<li>
<strong>Description</strong>: Enter <code>DNSBL Easy list</code>
</li>
<li>
<strong>EasyList Feeds</strong>:
<ul>
<li>Select <code>ON</code>, <code>EasyList w/o Elements</code>, enter <code>EasyListWOElements</code>
</li>
<li>Clicl on <strong>+ Add</strong> button</li>
<li>Select <code>ON</code>, <code>EasyPrivacy</code>, enter <code>EasyListWOElements</code>
</li>
</ul>
</li>
</ul>
</li>
<li>In <em>DNSBL - EasyList Settings</em> section, fill the following fields:
<ul>
<li>
<strong>Categories</strong>: Press CTRL or CMD (for Mac users) + click to select following categories:
<ul>
<li><code>EASYLIST Adservers</code></li>
<li><code>EASYLIST Adservers Popup</code></li>
<li><code>EASYLIST Adult Adservers</code></li>
<li><code>EASYLIST Adult Adservers Popup</code></li>
<li><code>EASYPRIVACY Tracking Servers</code></li>
<li><code>EASYPRIVACY Tracking International</code></li>
</ul>
</li>
<li>
<strong>List Action</strong>: Select <code>Unbound</code>
</li>
<li>
<strong>Update Frequency</strong>: Select <code>Once a day</code>
</li>
<li>
<strong>Weekly (Day of Week)</strong>: Select <code>Monday</code>
</li>
<li>
<strong>Enable Alexa Whitelist</strong>: <code>Not checked</code>
</li>
</ul>
</li>
<li>Click on the <strong>Save</strong> button once all field are filling</li>
</ul>
</li>
</ul>
<h2>
<a id="user-content-7-geoip" class="anchor" href="#7-geoip" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>7. GeoIP</h2>
<p>TODO</p>
<h2>
<a id="user-content-8-updateapply-configuration" class="anchor" href="#8-updateapply-configuration" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>8. Update/Apply configuration</h2>
<p>Once reputation, IPv4 and IPv6 black list, DNSBL and GeoIP are correctly configured, you need to apply configuration.</p>
<ul>
<li>To do it, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>Update</strong>
</li>
<li>In <em>Update Settings</em> section, fill the following fields:
<ul>
<li>
<strong>Select 'Force' option</strong>: Select <code>Reload</code>
</li>
<li>
<strong>Select 'Reload' option</strong>: Select <code>All</code>
</li>
<li>Click on <strong>Run</strong> button</li>
</ul>
</li>
</ul>
<h2>
<a id="user-content-9-verifications--troubleshooting" class="anchor" href="#9-verifications--troubleshooting" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>9. Verifications / Troubleshooting</h2>
<h3>
<a id="user-content-general" class="anchor" href="#general" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>General</h3>
<ul>
<li>To check if pfBlockerNG is running, go to <strong>Status</strong> &gt; <strong>Services</strong>
<ul>
<li>
<strong>Service</strong>: <code>dnsbl</code>
</li>
<li>
<strong>Descrption</strong>: <code>pfBlockerNG DNSBL Web Server</code>
</li>
<li>
<strong>Status</strong>: <code>Green</code>
</li>
</ul>
</li>
</ul>
<h3>
<a id="user-content-reputation" class="anchor" href="#reputation" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Reputation</h3>
<p>TODO</p>
<h3>
<a id="user-content-ipv4" class="anchor" href="#ipv4" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>IPv4</h3>
<p>TODO</p>
<h3>
<a id="user-content-ipv6" class="anchor" href="#ipv6" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>IPv6</h3>
<p>TODO</p>
<h3>
<a id="user-content-dnsbl" class="anchor" href="#dnsbl" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>DNSBL</h3>
<ul>
<li>To verify DNSBL is blocking somethings, from your laptop client, type the following command:</li>
</ul>
<pre><code>nslookup adservices.google.com
Server:   &lt;Your DNS IP Address&gt;
Address:  &lt;Your DNS IP Address&gt;#53

Non-authoritative answer:
Name: adservices.google.com
Address: 10.66.66.66 ---&gt; It is the DNSBL Virtual IP
</code></pre>
<ul>
<li>You can also go to a site with a lot of adverts, for example, <a href="http://www.yahoo.com" rel="nofollow">www.yahoo.com</a>. With your favourite packet capture software, Wireshark, run it on your client laptop while you navigate on Yahoo. In your packet capture, you probably see the following DNS request/response:</li>
</ul>
<pre><code>No.     Time           Source                Destination           Protocol Length Info
    193 3.642003       &lt;CLIENT IP ADDRESS&gt;   &lt;DNS IP ADDRESS&gt;      DNS      81     Standard query 0x2e50 A y.analytics.yahoo.com
    196 3.644553       &lt;DNS IP ADDRESS&gt;      &lt;CLIENT IP ADDRESS&gt;   DNS      97     Standard query response 0x2e50 A y.analytics.yahoo.com A 10.66.66.66
</code></pre>
<ul>
<li>Finally, you can check log files.
<ul>
<li>To do it, go to <strong>Services</strong> &gt; <strong>pfBlockerNG</strong> &gt; <strong>Logs</strong>
</li>
<li>In <em>Log/File Browser selections</em> section, fill the following fields:
<ul>
<li>
<strong>Log/File type</strong>: Select <code>Log File</code>
</li>
<li>
<strong>Log/File selection</strong>: Select one of following:
<ul>
<li>
<strong>pfblockerng.log</strong>: to see if update jobs are ok</li>
<li>
<strong>error.log</strong>: to see if anything is wrong</li>
<li>
<strong>dnsbl.log</strong>: to see all blocked requests</li>
<li>
<strong>extras.log</strong>: to see other things</li>
<li>
<strong>maxmind_ver</strong>: to see MaxMind GeoIP database update</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>
<a id="user-content-geoip" class="anchor" href="#geoip" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GeoIP</h3>
<p>TODO</p>