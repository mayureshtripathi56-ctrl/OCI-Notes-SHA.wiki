<html>
<body>
<!--StartFragment--><h1><span>🌐 IP Address &amp; RFC 1918 in Cloud and OCI</span></h1><h2><span>What is an IP Address?</span></h2><p class="isSelectedEnd"><span>An </span><strong><span>IP Address</span></strong><span> is like the </span><strong><span>address of a house</span></strong><span>.</span></p><p class="isSelectedEnd"><span>Just as a courier needs your house address to deliver a parcel, computers and servers need an IP address to communicate with each other.</span></p><p class="isSelectedEnd"><span>For example:</span></p><pre dir="ltr"><code dir="ltr"><span>House Address → 24, Park Road, Patna

Computer Address → 10.0.1.10</span></code></pre><p class="isSelectedEnd"><span>So, in simple words:</span></p><blockquote><p class="isSelectedEnd"><strong><span>An IP address identifies a device on a network.</span></strong></p></blockquote><p class="isSelectedEnd"><span>In OCI, resources such as Compute Instances, Databases and Load Balancers use IP addresses for communication.</span></p><div contenteditable="false"><hr></div><h1><span>🏠 Simple Real-Life Example</span></h1><p class="isSelectedEnd"><span>Imagine OCI as a large residential society.</span></p><pre dir="ltr"><code dir="ltr"><span>OCI Cloud
   │
   ▼
Virtual Cloud Network (VCN)
   │
   ├── House 1 → Server → 10.0.1.10
   ├── House 2 → Server → 10.0.1.20
   └── House 3 → Database → 10.0.2.10</span></code></pre><p class="isSelectedEnd"><span>Every resource needs its own address so that other resources know where to send data.</span></p><p class="isSelectedEnd"><span>That address is the </span><strong><span>IP Address</span></strong><span>.</span></p><div contenteditable="false"><hr></div><h1><span>🔒 Private IP vs 🌍 Public IP</span></h1><p class="isSelectedEnd"><span>There are mainly two types of IP addresses we commonly discuss in cloud networking.</span></p>
Private IP | Public IP
-- | --
Used inside a private network | Used over the Internet
Cannot normally be reached directly from the Internet | Can communicate over the Internet
Used between internal servers | Used when a resource needs Internet access
Example: 10.0.1.10 | Example: Internet-facing IP assigned by OCI

<div contenteditable="false"><hr></div><h1><span>🧠 Easy Way to Understand RFC 1918</span></h1><p class="isSelectedEnd"><span>Think of RFC 1918 as the government saying:</span></p><blockquote><p class="isSelectedEnd"><span>"These three large address areas are reserved for private use."</span></p></blockquote><p class="isSelectedEnd"><span>For example:</span></p><pre dir="ltr"><code dir="ltr"><span>RFC 1918 Private Address Space

10.x.x.x

172.16.x.x
to
172.31.x.x

192.168.x.x</span></code></pre><p class="isSelectedEnd"><span>Organizations can use these addresses inside their own networks.</span></p><p class="isSelectedEnd"><span>For example:</span></p><pre dir="ltr"><code dir="ltr"><span>Company A → 10.0.0.0/16

Company B → 10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><span>Both companies can use the same private range because their networks are separate.</span></p><p class="isSelectedEnd"><span>It is similar to two different apartment buildings both having:</span></p><pre dir="ltr"><code dir="ltr"><span>Flat Number 101</span></code></pre><p class="isSelectedEnd"><span>There is no confusion because the flats belong to different buildings.</span></p><div contenteditable="false"><hr></div><h1><span>☁️ How Does This Relate to Cloud?</span></h1><p class="isSelectedEnd"><span>When we create a cloud network, we need to decide:</span></p><blockquote><p class="isSelectedEnd"><span>"Which IP addresses will my cloud resources use?"</span></p></blockquote><p class="isSelectedEnd"><span>In OCI, the main private cloud network is called a:</span></p><h2><span>VCN — Virtual Cloud Network</span></h2><p class="isSelectedEnd"><span>Suppose we create:</span></p><pre dir="ltr"><code dir="ltr"><span>VCN → 10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><span>This means we are reserving a group of private IP addresses for our OCI network.</span></p><p class="isSelectedEnd"><span>Then we divide that VCN into smaller networks called:</span></p><h2><span>Subnets</span></h2><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>VCN
10.0.0.0/16
      │
      ├── Subnet 1 → 10.0.1.0/24
      │
      └── Subnet 2 → 10.0.2.0/24</span></code></pre><p class="isSelectedEnd"><span>Now servers can receive individual private IP addresses.</span></p><pre dir="ltr"><code dir="ltr"><span>Web Server
10.0.1.10

Application Server
10.0.1.20

Database Server
10.0.2.10</span></code></pre><div contenteditable="false"><hr></div><h1><span>🏢 Complete OCI Example</span></h1><p class="isSelectedEnd"><span>Imagine we are creating an OCI network for an e-commerce company.</span></p><pre dir="ltr"><code dir="ltr"><span>                OCI Cloud
                    │
                    ▼
            VCN: 10.0.0.0/16
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
    Public Subnet       Private Subnet
    10.0.1.0/24         10.0.2.0/24
          │                   │
          ▼                   ▼
      Web Server           Database
      10.0.1.10            10.0.2.10</span></code></pre><p class="isSelectedEnd"><span>Here:</span></p><ul data-spread="false"><li><code dir="ltr"><span>10.0.0.0/16</span></code><span> is the overall VCN network.</span></li><li><code dir="ltr"><span>10.0.1.0/24</span></code><span> is one subnet.</span></li><li><code dir="ltr"><span>10.0.2.0/24</span></code><span> is another subnet.</span></li><li><code dir="ltr"><span>10.0.1.10</span></code><span> may belong to a web server.</span></li><li><code dir="ltr"><span>10.0.2.10</span></code><span> may belong to a database server.</span></li></ul><p class="isSelectedEnd"><span>All these addresses belong to the RFC 1918 private address space.</span></p><div contenteditable="false"><hr></div><h1><span>🔢 What Do /8, /12 and /16 Mean?</span></h1><p class="isSelectedEnd"><span>The </span><code dir="ltr"><span>/8</span></code><span>, </span><code dir="ltr"><span>/12</span></code><span>, </span><code dir="ltr"><span>/16</span></code><span>, </span><code dir="ltr"><span>/24</span></code><span> values are called </span><strong><span>CIDR notation</span></strong><span>.</span></p><p class="isSelectedEnd"><span>At this stage, simply understand:</span></p><blockquote><p class="isSelectedEnd"><span>They tell us how large or small a network is.</span></p></blockquote><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>10.0.0.0/8</span></code></pre><p class="isSelectedEnd"><span>represents a very large private address range.</span></p><p class="isSelectedEnd"><span>From that large range, we can take a smaller portion for our OCI VCN.</span></p><p class="isSelectedEnd"><span>For example:</span></p><pre dir="ltr"><code dir="ltr"><span>Large RFC 1918 Range

10.0.0.0/8
      │
      ▼

OCI VCN
10.0.0.0/16
      │
      ├── 10.0.1.0/24
      └── 10.0.2.0/24</span></code></pre><p class="isSelectedEnd"><span>So remember:</span></p><pre dir="ltr"><code dir="ltr"><span>/8   → Larger Network

/16  → Smaller than /8

/24  → Smaller than /16</span></code></pre><p class="isSelectedEnd"><span>A detailed understanding of this comes under </span><strong><span>CIDR and Subnetting</span></strong><span>.</span></p><div contenteditable="false"><hr></div><h1><span>⭐ Important Point</span></h1><p class="isSelectedEnd"><span>Do not confuse:</span></p><pre dir="ltr"><code dir="ltr"><span>10.0.0.0/8</span></code></pre><p class="isSelectedEnd"><span>with:</span></p><pre dir="ltr"><code dir="ltr"><span>10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><code dir="ltr"><span>10.0.0.0/8</span></code><span> is the overall RFC 1918 private range.</span></p><p class="isSelectedEnd"><span>We may choose a smaller section such as:</span></p><pre dir="ltr"><code dir="ltr"><span>10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><span>for our OCI VCN.</span></p><p class="isSelectedEnd"><span>Then divide it further:</span></p><pre dir="ltr"><code dir="ltr"><span>VCN
10.0.0.0/16

├── Subnet A → 10.0.1.0/24
├── Subnet B → 10.0.2.0/24
└── Subnet C → 10.0.3.0/24</span></code></pre><div contenteditable="false"><hr></div><h1><span>⚠️ Why IP Planning is Important</span></h1><p class="isSelectedEnd"><span>Suppose your office already uses:</span></p><pre dir="ltr"><code dir="ltr"><span>On-Premises Network
10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><span>and you also create your OCI VCN as:</span></p><pre dir="ltr"><code dir="ltr"><span>OCI VCN
10.0.0.0/16</span></code></pre><p class="isSelectedEnd"><span>Now both networks use the same addresses.</span></p><p class="isSelectedEnd"><span>This creates confusion when we try to connect them.</span></p><p class="isSelectedEnd"><span>This is called:</span></p><h2><span>CIDR Overlap</span></h2><p class="isSelectedEnd"><span>A better design would be:</span></p><pre dir="ltr"><code dir="ltr"><span>On-Premises
10.0.0.0/16

OCI
10.10.0.0/16</span></code></pre><p class="isSelectedEnd"><span>Now both networks have different address spaces.</span></p><div contenteditable="false"><hr></div><h1><span>🧩 Simple Analogy</span></h1><p class="isSelectedEnd"><span>Imagine two cities.</span></p><p class="isSelectedEnd"><span>If both cities had the exact same:</span></p><pre dir="ltr"><code dir="ltr"><span>Road Name
House Number
Area Name</span></code></pre><p class="isSelectedEnd"><span>a courier might become confused about where to deliver something.</span></p><p class="isSelectedEnd"><span>Similarly, overlapping IP ranges can create routing problems between networks.</span></p><p class="isSelectedEnd"><span>That is why cloud architects plan IP ranges carefully.</span></p><div contenteditable="false"><hr></div><h1><span>☁️ RFC 1918 in OCI — Simple Flow</span></h1><pre dir="ltr"><code dir="ltr"><span>RFC 1918
Private IP Ranges
      │
      ▼
Choose a Private Range
      │
      ▼
Create OCI VCN
10.0.0.0/16
      │
      ▼
Create Subnets
      │
      ├── 10.0.1.0/24
      └── 10.0.2.0/24
      │
      ▼
Create Resources
      │
      ├── Server → 10.0.1.10
      └── Database → 10.0.2.10</span></code></pre><div contenteditable="false"><hr></div><h1><span>🎯 Interview Question</span></h1><h3><span>What is RFC 1918?</span></h3><p class="isSelectedEnd"><span>RFC 1918 defines IPv4 address ranges reserved for private networks.</span></p><p class="isSelectedEnd"><span>The three ranges are:</span></p><pre dir="ltr"><code dir="ltr"><span>10.0.0.0/8

172.16.0.0/12

192.168.0.0/16</span></code></pre><p class="isSelectedEnd"><span>These IP addresses are commonly used inside organizations, data centers and cloud networks.</span></p><div contenteditable="false"><hr></div><h3><span>How is RFC 1918 used in OCI?</span></h3><p class="isSelectedEnd"><span>In OCI, we commonly select private IP address space from RFC 1918 while designing a VCN.</span></p><p class="isSelectedEnd"><span>For example:</span></p><pre dir="ltr"><code dir="ltr"><span>VCN → 10.0.0.0/16

Subnet 1 → 10.0.1.0/24

Subnet 2 → 10.0.2.0/24</span></code></pre><p class="isSelectedEnd"><span>Resources created inside these subnets receive private IP addresses for internal communication.</span></p><div contenteditable="false"><hr></div><h1><span>🔑 Remember This</span></h1><pre dir="ltr"><code dir="ltr"><span>IP Address
     ↓
Address of a Device
     ↓
Private IP
     ↓
RFC 1918
     ↓
Private IP Ranges
     ↓
OCI VCN
     ↓
Subnets
     ↓
Compute / Database / Other Resources</span></code></pre><h2><span>One-Line Summary</span></h2><blockquote><p><strong><span>An IP address identifies a device on a network, while RFC 1918 defines private IPv4 ranges that can be used to build internal networks such as OCI VCNs and subnets.</span></strong></p></blockquote><!--EndFragment-->
</body>
</html>