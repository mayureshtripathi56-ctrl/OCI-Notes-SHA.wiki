<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>IP Address, Public &amp; Private IP, and RFC 1918</span></h1><h2><span>1. What is an IP Address?</span></h2><p><strong><span>IP</span></strong><span> stands for </span><strong><span>Internet Protocol</span></strong><span>.</span></p><p><span>An </span><strong><span>IP address</span></strong><span> is a unique numerical address assigned to a device connected to a network.</span></p><p><span>It helps devices </span><strong><span>identify and communicate with each other</span></strong><span> over a network.</span></p><h3><span>Simple Example</span></h3><p><span>Think of an IP address like the </span><strong><span>address of a house</span></strong><span>.</span></p><p><span>If someone wants to send a parcel to your house, they need your address.</span></p><p><span>Similarly, when one computer wants to send data to another computer, it needs the destination computer's </span><strong><span>IP address</span></strong><span>.</span></p><p><span>Example of an IPv4 address:</span></p><pre><code><span>192.168.1.10</span></code></pre><div><hr></div><h2><span>2. What is the Use of an IP Address?</span></h2><p><span>An IP address is mainly used for:</span></p><ul><li><p><strong><span>Identifying devices</span></strong><span> on a network.</span></p></li><li><p><strong><span>Sending and receiving data</span></strong><span> between devices.</span></p></li><li><p><span>Identifying the </span><strong><span>source</span></strong><span> and </span><strong><span>destination</span></strong><span> of network traffic.</span></p></li><li><p><span>Communication between computers, servers, mobiles and other network devices.</span></p></li><li><p><span>Accessing resources over a </span><strong><span>private network or the Internet</span></strong><span>.</span></p></li></ul><h3><span>Simple Communication</span></h3><pre><code><span>Computer A
192.168.1.10
      |
      | Sends Data
      ↓
Computer B
192.168.1.20</span></code></pre><p><span>The IP addresses tell the network:</span></p><pre><code><span>From where is the data coming?
            +
Where should the data go?</span></code></pre><div><hr></div><h1><span>3. Types of IP Addresses</span></h1><p><span>From the networking point of view, IP addresses can broadly be divided into:</span></p><pre><code><span>IP Address
    |
    ├── Private IP Address
    |
    └── Public IP Address</span></code></pre><div><hr></div><h2><span>4. Private IP Address</span></h2><p><span>A </span><strong><span>Private IP address</span></strong><span> is used for communication </span><strong><span>inside a private network</span></strong><span>.</span></p><p><span>Examples include:</span></p><ul><li><p><span>Home network</span></p></li><li><p><span>Office network</span></p></li><li><p><span>Company Data Center</span></p></li><li><p><span>Cloud network such as an </span><strong><span>OCI VCN</span></strong></p></li></ul><p><span>Example:</span></p><pre><code><span>10.0.0.10
192.168.1.20
172.16.5.10</span></code></pre><p><span>Private IP addresses are </span><strong><span>not directly reachable from the public Internet</span></strong><span>.</span></p><h3><span>Example</span></h3><p><span>Suppose an OCI VCN contains two servers:</span></p><pre><code><span>VCN: 10.0.0.0/16

Server-1
Private IP: 10.0.1.10

Server-2
Private IP: 10.0.1.20</span></code></pre><p><span>The servers can use their private IP addresses to communicate with each other within the network.</span></p><h3><span>Key Point</span></h3><blockquote><p><strong><span>Private IP = Communication within a private/internal network.</span></strong></p></blockquote><div><hr></div><h2><span>5. Public IP Address</span></h2><p><span>A </span><strong><span>Public IP address</span></strong><span> is an IP address that can be used for communication over the </span><strong><span>Internet</span></strong><span>.</span></p><p><span>It is globally unique and can be reachable through the public Internet, subject to firewall and security rules.</span></p><h3><span>Example</span></h3><p><span>An OCI Compute Instance may have:</span></p><pre><code><span>Private IP → 10.0.1.10

Public IP → 129.x.x.x</span></code></pre><p><span>The </span><strong><span>Private IP</span></strong><span> is used for internal communication inside the VCN.</span></p><p><span>The </span><strong><span>Public IP</span></strong><span> can be used when the instance needs to communicate with or be reached through the Internet.</span></p><h3><span>Key Point</span></h3><blockquote><p><strong><span>Public IP = Communication over the Internet.</span></strong></p></blockquote><div><hr></div><h1><span>6. Private IP vs Public IP</span></h1>
Feature | Private IP | Public IP
-- | -- | --
Used Where? | Inside a private network | Internet
Internet Routable? | No | Yes
Globally Unique? | No | Yes
Example | 10.0.0.10 | 129.x.x.x
Common Use | Internal server communication | Internet communication
Used in OCI? | Yes | Yes

<h3><span>Easy Way to Remember</span></h3><pre><code><span>10.x.x.x
172.16.x.x – 172.31.x.x
192.168.x.x</span></code></pre><p><span>These are the standard </span><strong><span>private IPv4 address ranges</span></strong><span>.</span></p><div><hr></div><h1><span>9. Why Was RFC 1918 Introduced?</span></h1><p><span>IPv4 addresses are limited.</span></p><p><span>If every computer, mobile, printer, server and other device required its own unique public IP address, the available IPv4 addresses would be consumed very quickly.</span></p><p><span>RFC 1918 allows organizations and individuals to use the </span><strong><span>same private IP ranges inside their own separate networks</span></strong><span>.</span></p><p><span>For example:</span></p><pre><code><span>Company A Server → 10.0.0.10

Company B Server → 10.0.0.10

Home Network     → 10.0.0.10</span></code></pre><p><span>This is possible because these devices exist inside </span><strong><span>different private networks</span></strong><span>.</span></p><p><span>Therefore, private addresses do not need to be globally unique.</span></p><div><hr></div><h1><span>10. Purpose of RFC 1918</span></h1><p><span>The main purposes of RFC 1918 are:</span></p><ul><li><p><span>Conserve limited </span><strong><span>IPv4 public addresses</span></strong><span>.</span></p></li><li><p><span>Provide IP address ranges for </span><strong><span>private networks</span></strong><span>.</span></p></li><li><p><span>Allow organizations to build internal networks without purchasing public IP addresses for every device.</span></p></li><li><p><span>Allow the same private IP ranges to be reused across different networks.</span></p></li><li><p><span>Separate </span><strong><span>internal network addressing</span></strong><span> from public Internet addressing.</span></p></li></ul><div><hr></div><h1><span> OCI Context</span></h1><p><span>In </span><strong><span>Oracle Cloud Infrastructure (OCI)</span></strong><span>, when we create a </span><strong><span>VCN (Virtual Cloud Network)</span></strong><span>, we normally assign it a private CIDR range.</span></p><p><span>Example:</span></p><pre><code><span>VCN
10.0.0.0/16</span></code></pre><p><span>Subnets can then be created from this address space.</span></p><p><span>Example:</span></p><pre><code><span>VCN
10.0.0.0/16
│
├── Public Subnet
│   └── 10.0.1.0/24
│
└── Private Subnet
    └── 10.0.2.0/24</span></code></pre><p><span>The addresses used inside these subnets are typically </span><strong><span>private IP addresses</span></strong><span>.</span></p><div><hr></div><h1><span>
</body>
</html>
---

## 2. IPv4 Address Fundamentals

An IPv4 address contains **32 binary bits**, displayed as four decimal numbers called **octets**.

```text
10.0.1.25
```

Each octet represents eight bits and can contain a value from `0` to `255`.

```text
8 bits  . 8 bits . 8 bits . 8 bits
   10   .   0    .   1    .   25
```

Every IPv4 address has two logical portions:

- **Network portion:** identifies the network or subnet.
- **Host portion:** identifies a device or network interface inside it.

### Layman analogy

```text
Network portion = Apartment building address
Host portion    = Flat number inside the building
```

The subnet mask tells the device where the building address ends and the flat number begins.

---

## 3. What Is a Subnet Mask?

A **subnet mask** is a 32-bit value that separates the network portion of an IPv4 address from its host portion.

Example:

```text
IP address:  10.0.1.25
Subnet mask: 255.255.255.0
CIDR:        /24
```

The mask tells us:

```text
10.0.1 = Network portion
25     = Host portion
```

Therefore, `10.0.1.25` belongs to network `10.0.1.0/24`.

### Why does a subnet mask contain 255 and 0?

In binary:

```text
255 = 11111111
  0 = 00000000
```

Therefore:

```text
255.255.255.0

11111111.11111111.11111111.00000000
|--------- 24 network bits ---------| 8 host bits
```

The 24 consecutive `1` bits explain why the mask is also written as `/24`.

### Why does the subnet mask matter?

A device uses the mask to determine:

- which subnet it belongs to;
- whether another IP address is local or remote;
- whether traffic can be sent directly;
- whether traffic must be sent to a router; and
- the size and boundaries of the network.

> **Definition:** A subnet mask identifies which IPv4 bits represent the network and which bits remain available for hosts.

---

## 4. What Is CIDR?

**CIDR** stands for **Classless Inter-Domain Routing**.

CIDR combines an IP address with a slash number called the **prefix length**:

```text
10.0.1.0/24
```

The prefix tells us how many of the 32 IPv4 bits belong to the network.

For `/24`:

```text
24 network bits + 8 host bits = 32 total bits
```

### Easy rule

```text
Smaller prefix → More host bits → Larger address block
Larger prefix  → Fewer host bits → Smaller address block
```

Therefore:

```text
/16 is larger than /24
/24 is larger than /26
/26 is larger than /28
```

### CIDR and subnet masks

CIDR and subnet masks express the same network boundary in different formats.

| CIDR | Subnet Mask | Total Addresses |
| --- | --- | ---: |
| `/16` | `255.255.0.0` | 65,536 |
| `/20` | `255.255.240.0` | 4,096 |
| `/24` | `255.255.255.0` | 256 |
| `/25` | `255.255.255.128` | 128 |
| `/26` | `255.255.255.192` | 64 |
| `/27` | `255.255.255.224` | 32 |
| `/28` | `255.255.255.240` | 16 |
| `/29` | `255.255.255.248` | 8 |
| `/30` | `255.255.255.252` | 4 |

### Core formulas

```text
Host bits       = 32 - prefix length
Total addresses = 2^(host bits)
```

Example for `/26`:

```text
Host bits       = 32 - 26 = 6
Total addresses = 2^6 = 64
```

---

## 5. What Is IP Subnetting?

**Subnetting** is the process of dividing a larger IP network into smaller, non-overlapping networks called **subnets**.

### Layman analogy

Imagine a large office building divided into departments:

```text
Office building
├── Sales department
├── Finance department
├── IT department
└── Operations department
```

Similarly, a cloud network can be divided by workload:

```text
OCI VCN
├── Public web subnet
├── Private application subnet
├── Private database subnet
└── Management subnet
```

### Why do organizations use subnetting?

Subnetting helps teams:

- separate workloads with different security requirements;
- organize resources by application tier, team or environment;
- apply different route tables and security controls;
- use address space efficiently;
- simplify troubleshooting;
- plan capacity for future growth; and
- integrate cloud and on-premises networks safely.

---

## 6. How Borrowing Host Bits Creates Subnets

When a network is divided, some host bits are reused as **subnet bits**. This is commonly called **borrowing host bits**.

The number of equal-size subnets is:

```text
Number of subnets = 2^(borrowed bits)
```

| Borrowed Bits | Binary Combinations | Equal Subnets |
| ---: | --- | ---: |
| 1 | `0`, `1` | 2 |
| 2 | `00`, `01`, `10`, `11` | 4 |
| 3 | `000` through `111` | 8 |
| 4 | `0000` through `1111` | 16 |

### Why borrow two bits for four subnets?

Two binary bits provide four unique combinations:

```text
00 → Subnet 1
01 → Subnet 2
10 → Subnet 3
11 → Subnet 4
```

Because `2^2 = 4`, two bits are required to create four equal subnets.

---

## 7. Worked Example: Divide a /24 into Four /26 Subnets

Start with:

```text
10.0.1.0/24
```

A `/24` contains:

```text
32 - 24 = 8 host bits
2^8 = 256 total addresses
```

We need four equal subnets:

```text
2^2 = 4
```

Therefore, borrow two host bits:

```text
Original prefix + borrowed bits = new prefix
/24 + 2 = /26
```

### Bit-level view

```text
Before subnetting: /24

24 network bits | 8 host bits
NNNNNNNN.NNNNNNNN.NNNNNNNN.HHHHHHHH


After subnetting: /26

24 original network bits | 2 subnet bits | 6 host bits
NNNNNNNN.NNNNNNNN.NNNNNNNN.SSHHHHHH
```

Six host bits remain:

```text
2^6 = 64 addresses per /26 subnet
```

### Find the block size

A `/26` mask is:

```text
255.255.255.192
```

Use the changing mask octet:

```text
Block size = 256 - 192 = 64
```

The subnet boundaries are therefore:

```text
0, 64, 128, 192
```

### Resulting subnets

| Subnet | Complete Range | Traditional Host Range | OCI-Assignable Range |
| --- | --- | --- | --- |
| `10.0.1.0/26` | `.0–.63` | `.1–.62` | `.2–.62` |
| `10.0.1.64/26` | `.64–.127` | `.65–.126` | `.66–.126` |
| `10.0.1.128/26` | `.128–.191` | `.129–.190` | `.130–.190` |
| `10.0.1.192/26` | `.192–.255` | `.193–.254` | `.194–.254` |

### First subnet explained

```text
Subnet:            10.0.1.0/26
Complete range:    10.0.1.0 – 10.0.1.63
Network address:   10.0.1.0
Traditional hosts: 10.0.1.1 – 10.0.1.62
Broadcast address: 10.0.1.63
```

In OCI:

```text
10.0.1.0  → Reserved: network address
10.0.1.1  → Reserved: subnet router/default gateway
10.0.1.2  → First assignable address
10.0.1.62 → Last assignable address
10.0.1.63 → Reserved: broadcast address
```

Thus:

```text
64 total addresses - 3 OCI-reserved addresses
= 61 OCI-assignable addresses
```

---

## 8. Worked Example: Divide a /16 into /24 Subnets

Start with:

```text
10.0.0.0/16
```

### Original capacity

```text
32 - 16 = 16 host bits
2^16 = 65,536 total addresses
```

To change from `/16` to `/24`, borrow eight host bits:

```text
24 - 16 = 8 borrowed bits
```

The number of `/24` subnets is:

```text
2^8 = 256 subnets
```

Each `/24` keeps eight host bits:

```text
2^8 = 256 total addresses per subnet
```

### Bit-level view

```text
Original /16

16 network bits | 16 host bits
NNNNNNNN.NNNNNNNN.HHHHHHHH.HHHHHHHH


New /24

16 original network bits | 8 subnet bits | 8 host bits
NNNNNNNN.NNNNNNNN.SSSSSSSS.HHHHHHHH
```

### Resulting pattern

The third octet identifies the `/24` subnet, while the fourth octet identifies an address inside it:

```text
10.0.SUBNET.HOST
```

Examples:

| Subnet Number | CIDR | Complete Range |
| ---: | --- | --- |
| 1 | `10.0.0.0/24` | `10.0.0.0–10.0.0.255` |
| 2 | `10.0.1.0/24` | `10.0.1.0–10.0.1.255` |
| 3 | `10.0.2.0/24` | `10.0.2.0–10.0.2.255` |
| … | … | … |
| 255 | `10.0.254.0/24` | `10.0.254.0–10.0.254.255` |
| 256 | `10.0.255.0/24` | `10.0.255.0–10.0.255.255` |

```text
65,536 parent addresses ÷ 256 subnets
= 256 addresses per /24 subnet
```

### Practical OCI allocation

You do not need to create all 256 subnets. Allocate only what is required and preserve space for growth:

```text
OCI VCN: 10.0.0.0/16
│
├── Public web subnet:       10.0.1.0/24
├── Private app subnet:      10.0.2.0/24
├── Private database subnet: 10.0.3.0/24
├── Management subnet:       10.0.4.0/24
└── Remaining ranges:        Reserved for future growth
```

---

## 9. Network, Host and Reserved Addresses

Consider `10.0.1.0/24`, containing 256 addresses from `10.0.1.0` through `10.0.1.255`.

### Traditional IPv4 interpretation

| Address | Purpose |
| --- | --- |
| `10.0.1.0` | Network address |
| `10.0.1.1–10.0.1.254` | Traditional host range |
| `10.0.1.255` | Broadcast address |

```text
256 total - 2 reserved = 254 traditional usable hosts
```

### OCI interpretation

OCI Networking reserves the first two and final address in each subnet CIDR.

| Address | OCI Treatment |
| --- | --- |
| `10.0.1.0` | Reserved: network address |
| `10.0.1.1` | Reserved: subnet router/default gateway |
| `10.0.1.2–10.0.1.254` | Assignable to OCI resources |
| `10.0.1.255` | Reserved: broadcast address |

```text
256 total - 3 OCI-reserved = 253 OCI-assignable addresses
```

### General versus OCI capacity

| CIDR | Total Addresses | Traditional Usable Hosts | OCI-Assignable Addresses* |
| --- | ---: | ---: | ---: |
| `/16` | 65,536 | 65,534 | 65,533 |
| `/20` | 4,096 | 4,094 | 4,093 |
| `/24` | 256 | 254 | 253 |
| `/25` | 128 | 126 | 125 |
| `/26` | 64 | 62 | 61 |
| `/27` | 32 | 30 | 29 |
| `/28` | 16 | 14 | 13 |
| `/29` | 8 | 6 | 5 |
| `/30` | 4 | 2 | 1 |

\*When the CIDR is used as an OCI subnet and the standard three-address reservation applies.

> **Interview point:** A general calculator may report 254 traditional hosts for a `/24`, whereas OCI makes 253 addresses assignable because it reserves the first two and the last address.

---

## 10. Validate Subnets with MXToolbox

[MXToolbox Subnet Calculator](https://mxtoolbox.com/subnetcalculator.aspx) accepts CIDR notation and displays information about the corresponding address range.

### Important limitation

MXToolbox validates a CIDR block; it does not decide how the parent network should be divided.

```text
Determine requirements
        ↓
Calculate the new prefix and subnet boundaries
        ↓
Enter each CIDR into MXToolbox
        ↓
Verify mask, range and address count
        ↓
Apply OCI-specific reservation rules
```

### MXToolbox walkthrough with actual screenshots

> **GitHub Wiki note:** Upload all five screenshot files to the `main` branch of the `OCI-Notes-SHA` repository. The raw GitHub image URLs below will then render them in the Wiki.

#### Screen 1: Open the calculator

Open `https://mxtoolbox.com/subnetcalculator.aspx`.

The page displays an IP/CIDR field, an optional mask selector and a **Calculate** button.

![MXToolbox Step 1 - Open the Subnet Calculator](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/MXToolbox_Step_1_Open_Calculator.jpg)

#### Screen 2: Enter the first subnet

Enter:

```text
10.0.1.0/26
```

You may type the CIDR directly or enter `10.0.1.0` and select `/26` from the mask menu.

![MXToolbox Step 2 - Enter 10.0.1.0/26](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/MXToolbox_Step_2_Enter_CIDR.jpg)

#### Screen 3: Calculate

Select **Calculate**. The expected result is:

![MXToolbox Step 3 - Calculated result for 10.0.1.0/26](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/MXToolbox_Step_3_Calculated_Result.jpg)

| MXToolbox Field | Result | Meaning |
| --- | --- | --- |
| Input | `10.0.1.0/26` | CIDR entered |
| CIDR | `10.0.1.0/26` | Calculated network |
| Input IP | `10.0.1.0` | Starting IP entered |
| CIDR IP Range | `10.0.1.0–10.0.1.63` | Complete CIDR block |
| IPs in Range | `64` | Total addresses |
| Mask Bits | `26` | Prefix length |
| Subnet Mask | `255.255.255.192` | Decimal subnet mask |
| Hex Subnet Mask | `FF.FF.FF.C0` | Hexadecimal mask |

#### Screen 4: Interpret the result

MXToolbox shows the complete range `10.0.1.0–10.0.1.63`.

![MXToolbox Step 4 - Interpret traditional IPv4 and OCI ranges](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/MXToolbox_Step_4_Interpret_Result.jpg)

```text
Traditional network address: 10.0.1.0
Traditional host range:      10.0.1.1 – 10.0.1.62
Broadcast address:           10.0.1.63

OCI-assignable range:        10.0.1.2 – 10.0.1.62
OCI-assignable count:        61
```

#### Screen 5: Validate the remaining subnets

Repeat the process for:

![MXToolbox Step 5 - Validate 10.0.1.192/26](https://github.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/blob/main/MXToolbox_Step_5_Validate_Remaining_Subnets%20(1).jpg)

```text
10.0.1.64/26
10.0.1.128/26
10.0.1.192/26
```

| CIDR Entered | MXToolbox Complete Range | OCI-Assignable Range |
| --- | --- | --- |
| `10.0.1.64/26` | `.64–.127` | `.66–.126` |
| `10.0.1.128/26` | `.128–.191` | `.130–.190` |
| `10.0.1.192/26` | `.192–.255` | `.194–.254` |

> **Professional practice:** Calculate first, use MXToolbox to verify, and then apply the provider-specific reservation and implementation rules.

---

## 11. Apply CIDR and Subnetting in OCI

An OCI **Virtual Cloud Network (VCN)** is a software-defined network. Its subnets use smaller, non-overlapping ranges from the VCN's address space.

### Example three-tier architecture

```text
OCI VCN: 10.0.0.0/16
│
├── Public web tier:         10.0.1.0/24
├── Private application:     10.0.2.0/24
├── Private database:        10.0.3.0/24
└── Management:              10.0.4.0/24
```

### OCI design rules

- A subnet CIDR must fit within the VCN address space.
- Subnet CIDRs must not overlap.
- The first two and final addresses of each subnet CIDR are reserved.
- Regional subnets are generally preferred for flexibility.
- Capacity planning must include load balancers, databases, private endpoints and future resources.
- Connected OCI, on-premises and other-cloud networks should use non-overlapping CIDRs.

### Public versus private subnet

A CIDR does **not** make a subnet public or private by itself.

- A **public subnet** permits public IPv4 assignment to VNICs and normally uses an Internet Gateway route when internet access is required.
- A **private subnet** prohibits public IPv4 assignment to its VNICs.

Connectivity depends on public-IP assignment, routing and security controls—not on the CIDR alone.

---

## 12. CIDR Overlap: A Common Architecture Error

Suppose the on-premises network already uses:

```text
On-premises: 10.0.0.0/16
```

Creating the same range in OCI causes overlap:

```text
OCI VCN:     10.0.0.0/16   ❌
```

When connected through Site-to-Site VPN, FastConnect or peering, routing becomes ambiguous because both networks claim the same destination space.

A safer plan could be:

```text
On-premises: 10.0.0.0/16
OCI VCN:     10.20.0.0/16  ✅
```

---

## 13. Professional Subnet-Design Method

### Step 1: Gather requirements

- Count current resources and estimate growth.
- Identify application tiers and environments.
- Identify public, private and management workloads.
- List every network that may connect later.

### Step 2: Choose the VCN address space

- Prefer an RFC 1918 private range for internal cloud networking.
- Confirm that it does not overlap with connected networks.
- Leave enough unallocated space for future subnets.

### Step 3: Size the subnets

- Calculate addresses required by each workload.
- Include OCI-reserved addresses.
- Include managed services, endpoints and failover capacity.
- Avoid unnecessarily large or dangerously small subnets.

### Step 4: Calculate boundaries

- Determine the new prefix.
- Calculate the subnet mask and block size.
- List the network boundaries.
- Confirm that every subnet remains inside the parent VCN.

### Step 5: Validate

- Check the calculation manually.
- Verify each CIDR with MXToolbox.
- Apply OCI-specific reservation rules.
- Review the plan for overlap and expansion space.

### Step 6: Document before deployment

Record VCN/subnet names, CIDRs, purposes, capacity, routing, security controls, ownership and change history.

---

## 14. Cloud Architect Checklist

- [ ] The VCN CIDR meets current and projected capacity.
- [ ] Every subnet has a documented purpose.
- [ ] Subnet CIDRs are inside the VCN range.
- [ ] Subnet CIDRs do not overlap.
- [ ] Connected networks use different CIDRs.
- [ ] OCI-reserved addresses are included in capacity calculations.
- [ ] Public and private workloads are separated appropriately.
- [ ] Space is preserved for future subnets.
- [ ] Calculations are verified manually and with MXToolbox.
- [ ] The design is recorded before implementation.

---

## 15. Common Mistakes and Corrections

| Mistake | Correct Understanding |
| --- | --- |
| A larger slash number means a larger network | A larger prefix leaves fewer host bits and creates a smaller block |
| MXToolbox decides how to divide the network | The architect chooses the design; MXToolbox verifies each CIDR |
| Every address shown in the range can be assigned | Network, broadcast and provider-reserved addresses reduce capacity |
| A private RFC 1918 CIDR automatically creates a private subnet | OCI subnet type, routing and IP-assignment rules determine connectivity |
| Overlapping CIDRs are acceptable if networks are currently separate | Future VPN, FastConnect or peering can turn overlap into a routing problem |
| Today’s instance count is sufficient for sizing | Capacity planning must include growth, services and failover requirements |

---

## 16. Interview Questions and Answers

### What is a subnet mask?

A subnet mask is a 32-bit value that separates the network portion of an IPv4 address from the host portion. For example, `255.255.255.0` is equivalent to `/24`.

### What is CIDR?

CIDR represents an IP network using an address and prefix length, such as `10.0.1.0/24`. The prefix identifies the network portion and determines the block size.

### What is subnetting?

Subnetting divides a larger IP network into smaller, non-overlapping networks. It supports organization, security segmentation, routing control and efficient address allocation.

### Why are two bits borrowed to create four subnets?

The number of subnets is `2^(borrowed bits)`. Two borrowed bits provide `00`, `01`, `10` and `11`, creating four equal subnets.

### How many /24 subnets can be created from a /16?

Eight bits are borrowed because `24 - 16 = 8`. Therefore, `2^8 = 256` `/24` subnets can be created, each with 256 total addresses.

### How many addresses exist in a /26?

A `/26` leaves six host bits, so it contains `2^6 = 64` total IPv4 addresses.

### How many addresses can OCI assign from a /26 subnet?

OCI reserves the first two and final address. Therefore, a `/26` provides `64 - 3 = 61` assignable addresses.

### How would you validate a subnet calculation?

Calculate the prefix, subnet mask, block size and boundaries manually; verify each CIDR in MXToolbox; and then apply OCI-specific reservation, overlap and capacity rules.

### What is CIDR overlap?

CIDR overlap occurs when two networks claim the same or intersecting address space. It can prevent reliable routing between VCNs, on-premises networks or other cloud environments.

---

## 17. Practical Lab

### Scenario

```text
Parent network: 10.10.20.0/24
Requirement:    Four equal OCI subnets
```

### Tasks

1. Calculate the borrowed bits.
2. Determine the new prefix.
3. Calculate the subnet mask.
4. List all four subnet boundaries.
5. Calculate total and OCI-assignable addresses per subnet.
6. Verify every CIDR with MXToolbox.
7. Assign a business purpose to each subnet.

### Expected design

```text
Borrowed bits:       2
New prefix:          /26
Subnet mask:         255.255.255.192
Total per subnet:    64
OCI assignable:      61

Web:         10.10.20.0/26
Application: 10.10.20.64/26
Database:    10.10.20.128/26
Management:  10.10.20.192/26
```

---

## 18. Employer-Friendly Summary

This topic demonstrates the ability to:

- translate workload requirements into an IP addressing plan;
- calculate CIDR blocks, subnet masks and address capacity;
- divide networks into correctly aligned, non-overlapping subnets;
- account for OCI-specific address reservations;
- verify calculations using MXToolbox;
- plan secure three-tier OCI network segmentation; and
- avoid overlap in hybrid and multi-cloud environments.

### Portfolio statement

> Designed and validated an OCI IPv4 addressing plan using CIDR and subnetting principles, including non-overlapping VCN/subnet ranges, workload segmentation, provider-reserved address capacity and MXToolbox verification.

---

## 19. Quick Revision

```text
IPv4 address      = 32 bits
Subnet mask       = Separates network and host portions
CIDR              = Address + prefix, such as 10.0.1.0/24
Host bits         = 32 - prefix
Total addresses   = 2^(host bits)
Equal subnets     = 2^(borrowed bits)
Block size        = 256 - changing mask octet
Subnetting        = Dividing a large network into smaller networks
OCI reservation   = First two + final address of each subnet CIDR
MXToolbox          = Verification tool, not the design decision-maker
```

## Final Takeaway

> **CIDR defines the size and boundary of an IP network, a subnet mask expresses that boundary, subnetting divides the network into smaller address blocks, MXToolbox verifies the calculation, and OCI rules determine the assignable capacity.**

---

## References

- [Oracle Cloud Infrastructure: Networking Overview](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)
- [Oracle Cloud Infrastructure: Overview of VCNs and Subnets](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/Overview_of_VCNs_and_Subnets.htm)
- [Oracle Cloud Foundation: Segregation and Segmentation](https://docs.oracle.com/en/cloud/foundation/cloud_architecture/network/segregationandsegmentation.html)
- [MXToolbox Subnet Calculator](https://mxtoolbox.com/subnetcalculator.aspx)

<img width="1800" height="3000" alt="OCI_CIDR_Subnetting_MXToolbox_Professional_Infographic" src="https://github.com/user-attachments/assets/59c648b6-6d86-4410-bc15-192439c30938" />

