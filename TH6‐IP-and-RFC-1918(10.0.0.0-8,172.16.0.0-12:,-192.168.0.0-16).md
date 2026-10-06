<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>IP Address, Public &amp; Private IP, and RFC 1918</span></h1><h2><span>1. What is an IP Address?</span></h2><p><strong><span>IP</span></strong><span> stands for </span><strong><span>Internet Protocol</span></strong><span>.</span></p><p><span>An </span><strong><span>IP address</span></strong><span> is a numerical address assigned to a device connected to a network.</span></p><p><span>It helps devices identify each other and communicate over a network.</span></p><h3><span>Simple Example</span></h3><p><span>Think of an IP address like a </span><strong><span>house address</span></strong><span>.</span></p><p><span>A house address tells where a parcel should be delivered.</span></p><p><span>Similarly, an IP address tells the network where data should be sent.</span></p><p><span>Example:</span></p><pre><code><span>192.168.1.10</span></code></pre><div><hr></div><h2><span>2. Uses of an IP Address</span></h2><p><span>An IP address is mainly used to:</span></p><ul><li><p><span>Identify a device on a network.</span></p></li><li><p><span>Identify the source and destination of data.</span></p></li><li><p><span>Send and receive data between devices.</span></p></li><li><p><span>Allow communication between computers, servers, mobiles, and other network devices.</span></p></li><li><p><span>Access resources over a private network or the Internet.</span></p></li></ul><h3><span>Simple Example</span></h3><pre><code><span>Computer A
192.168.1.10
      |
      | Sends Data
      ↓
Computer B
192.168.1.20</span></code></pre><p><span>The network uses the IP addresses to identify:</span></p><pre><code><span>Where is the data coming from?

Where should the data go?</span></code></pre><div><hr></div><h2><span>3. Types of IP Addresses</span></h2><p><span>IP addresses can broadly be divided into two types:</span></p><pre><code><span>IP Address
    |
    +-- Private IP Address
    |
    +-- Public IP Address</span></code></pre><div><hr></div><h2><span>4. Private IP Address</span></h2><p><span>A </span><strong><span>Private IP address</span></strong><span> is mainly used for communication inside a </span><strong><span>private or internal network</span></strong><span>.</span></p><p><span>Private IP addresses are commonly used in:</span></p><ul><li><p><span>Home networks</span></p></li><li><p><span>Office networks</span></p></li><li><p><span>Data centers</span></p></li><li><p><span>Cloud networks such as an OCI VCN</span></p></li></ul><p><span>Examples:</span></p><pre><code><span>10.0.0.10

172.16.5.10

192.168.1.20</span></code></pre><p><span>Private IP addresses are </span><strong><span>not directly routable over the public Internet</span></strong><span>.</span></p><h3><span>Example</span></h3><p><span>Suppose two servers are running inside an OCI VCN:</span></p><pre><code><span>VCN: 10.0.0.0/16

Server 1
Private IP: 10.0.1.10

Server 2
Private IP: 10.0.1.20</span></code></pre><p><span>Both servers can communicate with each other using their private IP addresses.</span></p><h3><span>Key Point</span></h3><p><strong><span>Private IP = Used mainly for communication inside a private network.</span></strong></p><div><hr></div><h2><span>5. Public IP Address</span></h2><p><span>A </span><strong><span>Public IP address</span></strong><span> is an IP address used for communication over the </span><strong><span>Internet</span></strong><span>.</span></p><p><span>A public IP address is globally unique and can be reachable through the Internet, depending on routing and security rules.</span></p><h3><span>Example</span></h3><p><span>An OCI Compute Instance may have:</span></p><pre><code><span>Private IP: 10.0.1.10

Public IP: 129.x.x.x</span></code></pre><p><span>The private IP is used for internal communication.</span></p><p><span>The public IP is used when the instance needs to communicate over the Internet.</span></p><h3><span>Key Point</span></h3><p><strong><span>Public IP = Used for communication over the Internet.</span></strong></p><div><hr></div><h2><span>6. Private IP vs Public IP</span></h2>
Feature | Private IP | Public IP
-- | -- | --
Used for | Internal network communication | Internet communication
Internet routable | No | Yes
Globally unique | No | Yes
Example | 10.0.0.10 | 129.x.x.x
Common use | Internal servers and devices | Internet-facing communication

<div><hr></div><h2><span>7. What is RFC 1918?</span></h2><p><strong><span>RFC</span></strong><span> stands for </span><strong><span>Request for Comments</span></strong><span>.</span></p><p><strong><span>RFC 1918</span></strong><span> defines specific IPv4 address ranges that are reserved for use as </span><strong><span>Private IP addresses</span></strong><span>.</span></p><p><span>These addresses can be used inside private networks such as:</span></p><ul><li><p><span>Home networks</span></p></li><li><p><span>Office networks</span></p></li><li><p><span>Data centers</span></p></li><li><p><span>Cloud networks</span></p></li></ul><h3><span>Key Point</span></h3><p><strong><span>RFC 1918 defines the IPv4 address ranges reserved for private networking.</span></strong></p><div><hr></div><h2><span>8. RFC 1918 Private IP Ranges</span></h2><p><span>RFC 1918 defines three private IPv4 address ranges.</span></p><h3><span>Range 1</span></h3><pre><code><span>10.0.0.0 - 10.255.255.255</span></code></pre><p><span>CIDR:</span></p><pre><code><span>10.0.0.0/8</span></code></pre><h3><span>Range 2</span></h3><pre><code><span>172.16.0.0 - 172.31.255.255</span></code></pre><p><span>CIDR:</span></p><pre><code><span>172.16.0.0/12</span></code></pre><h3><span>Range 3</span></h3><pre><code><span>192.168.0.0 - 192.168.255.255</span></code></pre><p><span>CIDR:</span></p><pre><code><span>192.168.0.0/16</span></code></pre><h3><span>Easy Way to Remember</span></h3><pre><code><span>10.x.x.x

172.16.x.x to 172.31.x.x

192.168.x.x</span></code></pre><div><hr></div><h2><span>9. Why Was RFC 1918 Introduced?</span></h2><p><span>The number of available IPv4 addresses is limited.</span></p><p><span>If every device in every home, office, and organization required a unique public IPv4 address, the available public IPv4 addresses would be consumed very quickly.</span></p><p><span>RFC 1918 helps solve this problem by allowing private networks to reuse the same private IP addresses.</span></p><h3><span>Example</span></h3><pre><code><span>Company A Server: 10.0.0.10

Company B Server: 10.0.0.10

Home Network Device: 10.0.0.10</span></code></pre><p><span>All three can use the same private IP address because they are located inside different private networks.</span></p><p><span>Therefore, private IP addresses do not need to be globally unique.</span></p><div><hr></div><h2><span>10. Purpose of RFC 1918</span></h2><p><span>The main purposes of RFC 1918 are:</span></p><ul><li><p><span>Conserve limited public IPv4 addresses.</span></p></li><li><p><span>Provide dedicated IPv4 ranges for private networks.</span></p></li><li><p><span>Allow private IP addresses to be reused across different networks.</span></p></li><li><p><span>Reduce the need for every internal device to have a public IP address.</span></p></li><li><p><span>Separate internal network addressing from public Internet addressing.</span></p></li></ul><div><hr></div><h2><span>11. OCI Context</span></h2><p><span>In </span><strong><span>Oracle Cloud Infrastructure (OCI)</span></strong><span>, a </span><strong><span>VCN - Virtual Cloud Network</span></strong><span> is commonly created using a private CIDR range.</span></p><p><span>Example:</span></p><pre><code><span>VCN: 10.0.0.0/16</span></code></pre><p><span>Subnets can then be created from this VCN address range.</span></p><p><span>Example:</span></p><pre><code><span>VCN
10.0.0.0/16
      |
      +-- Public Subnet
      |      10.0.1.0/24
      |
      +-- Private Subnet
             10.0.2.0/24</span></code></pre><p><span>These CIDR ranges provide the IP address space that can be assigned to resources inside the VCN.</span></p><div><hr></div><h1><span>Quick Revision</span></h1><pre><code><span>IP Address
     |
     +-- Private IP
     |      |
     |      +-- Used inside private networks
     |
     +-- Public IP
            |
            +-- Used for Internet communication</span></code></pre><pre><code><span>RFC 1918
     |
     +-- Defines Private IPv4 Ranges
             |
             +-- 10.0.0.0/8
             |
             +-- 172.16.0.0/12
             |
             +-- 192.168.0.0/16</span></code></pre><p><strong><span>In simple words:</span></strong></p><p><span>An </span><strong><span>IP address</span></strong><span> identifies a device on a network.</span></p><p><span>A </span><strong><span>Private IP address</span></strong><span> is mainly used inside a private network.</span></p><p><span>A </span><strong><span>Public IP address</span></strong><span> is used for Internet communication.</span></p><p><strong><span>RFC 1918</span></strong><span> defines the IPv4 address ranges reserved for private networks.</span></p></body></html><!--EndFragment-->
</body>
</html>