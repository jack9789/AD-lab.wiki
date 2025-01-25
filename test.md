<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Active Directory Home Lab Setup</h1>
<h2>Overview</h2>
<p>This document details the setup of an Active Directory (AD) home lab using VMware Workstation. The lab includes a pfSense firewall, an Active Directory Domain Controller, a file server, Windows clients, and a Linux client.</p>
<h2>Lab Topology</h2>
<pre><code>                 Internet
                     │
                 Router
                     │
               pfSense Firewall
               (192.168.2.1)
                     │
    ┌───────────────┴───────────────┐
    │                               │
 Active Directory Server         SRV1 (File Server)
 (192.168.2.10)                  (192.168.2.20)
    │                               │
 ┌───────────────┬───────────────┐
 │               │               │
Win Client 1   Win Client 2   Linux Client
</code></pre>
<h2>Virtual Machines</h2>

VM Name | Role | OS | IP Address
-- | -- | -- | --
pfSense | Firewall/Gateway | pfSense | 192.168.2.1
AD Server | Domain Controller | Windows Server 2019 | 192.168.2.10
SRV1 | File Server | Windows Server 2019 | 192.168.2.20
Windows Client 1 | Workstation | Windows 10 | DHCP
Windows Client 2 | Workstation | Windows 10 | DHCP
Linux Client | Workstation | Ubuntu | DHCP


<h2>Setup Steps</h2>
<h3>1. <strong>Install pfSense as Firewall</strong></h3>
<ul>
<li>Assign <strong>WAN</strong> (Bridged to Router) and <strong>LAN</strong> (192.168.2.1/24)</li>
<li>Enable <strong>DHCP on LAN</strong> (to distribute IPs to clients)</li>
<li>Set <strong>DNS Forwarding</strong> to use AD DNS</li>
</ul>
<h3>2. <strong>Install &amp; Configure Active Directory Server</strong></h3>
<ul>
<li>Install Windows Server 2019</li>
<li>Assign static IP <strong>192.168.2.10</strong></li>
<li>Install <strong>Active Directory Domain Services (AD DS)</strong></li>
<li>Promote Server to <strong>Domain Controller</strong> (Domain: <code inline="">jack.local</code>)</li>
<li>Configure <strong>DNS</strong> to forward to pfSense</li>
<li>Configure <strong>DHCP Server</strong> for automatic client IP assignment</li>
</ul>
<h3>3. <strong>Configure SRV1 as File Server</strong></h3>
<ul>
<li>Assign static IP <strong>192.168.2.20</strong></li>
<li>Install <strong>File Server Role</strong></li>
<li>Create a shared folder <code inline="">\srv1\public</code> with domain user access</li>
</ul>
<h3>4. <strong>Join Clients to AD Domain</strong></h3>
<h4>Windows Clients:</h4>
<ol>
<li>Set DNS to <strong>192.168.2.10</strong></li>
<li>Join domain via <strong>System Properties → Change Settings → Domain: <code inline="">jack.local</code></strong></li>
<li>Restart and log in with <strong>domain credentials</strong></li>
</ol>
<h4>Linux Client (Ubuntu):</h4>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt install -y realmd sssd adcli
sudo realm join jack.local -U Administrator
</code></pre>
<h3>5. <strong>Group Policy Management</strong></h3>
<ul>
<li>Configure a <strong>GPO</strong> to map <code inline="">\srv1\public</code> as <code inline="">Z:</code> drive for all domain users:
<ol>
<li>Open <strong>Group Policy Management</strong></li>
<li>Create a new <strong>GPO: "Map Public Drive"</strong></li>
<li>Go to <strong>User Configuration → Preferences → Drive Maps</strong></li>
<li>New Drive Map → Path: <code inline="">\srv1\public</code> → Assign letter <code inline="">Z:</code></li>
<li>Link GPO to <strong>domain users OU</strong></li>
</ol>
</li>
</ul>
<h3>6. <strong>Testing &amp; Verification</strong></h3>
<ul>
<li>Check domain join with:
<pre><code class="language-powershell">Get-ADComputer -Filter *
</code></pre>
</li>
<li>Test file server access from Windows clients:
<pre><code class="language-cmd">net use Z: \\srv1\public
</code></pre>
</li>
<li>Test Linux access:
<pre><code class="language-bash">smbclient -L //srv1 -U DOMAIN\User
</code></pre>
</li>
</ul>
<h2>Additional Enhancements</h2>
<ul>
<li>Implement <strong>Remote Desktop (RDP) for Admin PC</strong></li>
<li>Automate <strong>GPO Export &amp; Backup</strong> with PowerShell</li>
<li>Document all configurations in a GitHub repository</li>
</ul>
<h2>Summary</h2>
<p>This lab simulates a <strong>corporate IT infrastructure</strong> with:
✅ <strong>Active Directory for centralized authentication</strong>
✅ <strong>pfSense as a firewall &amp; network manager</strong>
✅ <strong>File server for shared access across domain users</strong>
✅ <strong>Windows &amp; Linux client domain integration</strong></p>
<p>This setup provides practical hands-on experience for <strong>System Administration &amp; Cybersecurity</strong> roles.</p></body></html><!--EndFragment-->
</body>
</html>