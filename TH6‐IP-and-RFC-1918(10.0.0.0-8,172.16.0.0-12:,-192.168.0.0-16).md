# 🌐 IP Address & RFC 1918 in Cloud and OCI

## What is an IP Address?

An **IP Address (Internet Protocol Address)** is a logical address used to identify a device or network interface on a network.

Think of it like a **house address**.

Just as a courier needs your house address to deliver a parcel, computers and servers need IP addresses to send data to the correct destination.

### Example

```text
House Address   -> 24, Park Road, Patna
Computer Address -> 10.0.1.10
```

In simple words:

> **An IP address tells the network where a device or resource is located.**

In OCI, resources such as Compute Instances, Databases, Load Balancers and VNICs use IP addresses for communication.

---

## Private IP vs Public IP

| Private IP | Public IP |
| --- | --- |
| Used inside a private network | Used for Internet communication |
| Not directly routable over the public Internet | Globally routable |
| Commonly used for communication between internal resources | Used when a resource needs Internet connectivity |
| Example: `10.0.1.10` | Example: Public IP assigned by OCI |

### Simple Analogy

```text
Private IP = Flat Number inside an apartment building
Public IP  = Main address of the apartment building
```

---

## What is RFC 1918?

**RFC 1918** is an Internet standard that defines IPv4 address ranges reserved for **private networks**.

In simple words:

> **RFC 1918 tells us which IPv4 address ranges can be used inside private networks.**

These private addresses are commonly used inside:

- Home networks
- Company networks
- Data centers
- Cloud networks
- OCI Virtual Cloud Networks (VCNs)

RFC 1918 private IP addresses are **not directly routable over the public Internet**.

---

## RFC 1918 Private IPv4 Ranges

RFC 1918 defines three private IPv4 ranges:

| Private IP Range | CIDR |
| --- | --- |
| `10.0.0.0 - 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 - 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 - 192.168.255.255` | `192.168.0.0/16` |

### Easy Way to Remember

```text
RFC 1918

10.x.x.x

172.16.x.x
to
172.31.x.x

192.168.x.x
```

Examples of RFC 1918 private IP addresses:

```text
10.1.1.10
172.16.10.20
192.168.1.100
```

---

## Why Do We Need RFC 1918?

Public IPv4 addresses are limited.

If every laptop, server, database, printer and mobile device needed its own public IPv4 address, a huge number of public IP addresses would be required.

RFC 1918 allows organizations to reuse private IP addresses inside their own separate networks.

For example:

```text
Company A
Server -> 10.0.0.10

Company B
Server -> 10.0.0.10
```

Both companies can use the same private IP because their internal networks are separate.

### Real-Life Analogy

Two different apartment buildings can both have:

```text
Flat 101
```

There is no conflict because the flats are in different buildings.

Similarly, different private networks can use the same RFC 1918 addresses.

---

## How Does RFC 1918 Relate to Cloud?

Cloud providers allow customers to create private virtual networks.

```text
OCI   -> VCN
AWS   -> VPC
Azure -> VNet
```

In OCI, the virtual network is called a:

**VCN - Virtual Cloud Network**

When creating a VCN, we define the IP address space that resources inside the VCN can use.

For example:

```text
OCI VCN
10.0.0.0/16
```

This address block comes from the larger RFC 1918 private range:

```text
10.0.0.0/8
```

---

## RFC 1918 in OCI

Suppose we create an OCI VCN using:

```text
VCN
10.0.0.0/16
```

We can divide the VCN into smaller networks called **subnets**.

Example:

```text
VCN
10.0.0.0/16
     |
     |-- Public Subnet  -> 10.0.1.0/24
     |
     |-- Private Subnet -> 10.0.2.0/24
```

Resources inside these subnets can receive private IP addresses.

Example:

```text
Web Server        -> 10.0.1.10
Application Server -> 10.0.1.20
Database Server   -> 10.0.2.10
```

---

## Complete OCI Example

```text
                    OCI
                     |
                     v
             VCN: 10.0.0.0/16
                     |
          -------------------------
          |                       |
          v                       v

   Public Subnet            Private Subnet
   10.0.1.0/24              10.0.2.0/24
          |                       |
          v                       v

      Web Server               Database
      10.0.1.10                10.0.2.10
```

Here:

- `10.0.0.0/16` = VCN address range
- `10.0.1.0/24` = Public subnet
- `10.0.2.0/24` = Private subnet
- `10.0.1.10` = Web server private IP
- `10.0.2.10` = Database private IP

---

## What Do /8, /12, /16 and /24 Mean?

Values such as `/8`, `/12`, `/16` and `/24` are called **CIDR notation**.

CIDR notation helps define the size of a network.

For now, remember this simple rule:

```text
Smaller CIDR number = Larger network
Larger CIDR number  = Smaller network
```

Example:

```text
/8  -> Very large network
/16 -> Smaller than /8
/24 -> Smaller than /16
```

Example hierarchy:

```text
RFC 1918 Range
10.0.0.0/8
      |
      v
OCI VCN
10.0.0.0/16
      |
      |-- Subnet 1 -> 10.0.1.0/24
      |
      |-- Subnet 2 -> 10.0.2.0/24
```

---

## Important: Do Not Confuse /8 and /16

`10.0.0.0/8` is the complete RFC 1918 private range beginning with `10`.

An OCI VCN may use a smaller portion of this private address space, such as:

```text
10.0.0.0/16
```

Then that VCN can be divided into smaller subnets:

```text
VCN
10.0.0.0/16

|-- 10.0.1.0/24
|-- 10.0.2.0/24
|-- 10.0.3.0/24
```

---

## Why is IP Planning Important?

Suppose your on-premises network already uses:

```text
10.0.0.0/16
```

and you create your OCI VCN using exactly the same range:

```text
10.0.0.0/16
```

The two networks now have overlapping IP address spaces.

This is called **CIDR overlap**.

### Bad Design

```text
On-Premises -> 10.0.0.0/16
OCI VCN     -> 10.0.0.0/16
```

### Better Design

```text
On-Premises -> 10.0.0.0/16
OCI VCN     -> 10.10.0.0/16
```

CIDR planning becomes especially important when connecting OCI with:

- On-premises data centers
- Other VCNs
- Site-to-Site VPN
- OCI FastConnect
- VCN Peering
- Other cloud providers

---

## Simple OCI Networking Flow

```text
RFC 1918
Private IPv4 Ranges
        |
        v
Choose Private Address Space
        |
        v
Create OCI VCN
10.0.0.0/16
        |
        v
Create Subnets
        |
        |-- 10.0.1.0/24
        |
        |-- 10.0.2.0/24
        |
        v
Create Resources
        |
        |-- Web Server -> 10.0.1.10
        |
        |-- Database   -> 10.0.2.10
```

---

## Interview Question: What is RFC 1918?

**Answer:**

RFC 1918 is an Internet standard that defines IPv4 address ranges reserved for private networks.

The three RFC 1918 private ranges are:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

These addresses are commonly used inside organizations, data centers and cloud networks and are not directly routable over the public Internet.

---

## How is RFC 1918 Used in OCI?

RFC 1918 private address ranges are commonly used when designing OCI VCN address space.

Example:

```text
VCN      -> 10.0.0.0/16
Subnet 1 -> 10.0.1.0/24
Subnet 2 -> 10.0.2.0/24
```

Resources inside these subnets can receive private IP addresses such as:

```text
Web Server -> 10.0.1.10
Database   -> 10.0.2.10
```

---

## Quick Revision

```text
IP Address
     |
     v
Address of a Device
     |
     v
Private IP
     |
     v
RFC 1918
     |
     v
Defines Private IPv4 Ranges
     |
     v
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
     |
     v
OCI VCN
     |
     v
Subnets
     |
     v
Compute / Database / Other Resources
```

---

## One-Line Summary

> **An IP address identifies a device on a network, while RFC 1918 defines private IPv4 address ranges commonly used to build internal networks such as OCI VCNs and subnets.**

<img width="1024" height="1536" alt="ChatGPT Image Sep 23, 2026, 12_10_22 PM" src="https://github.com/user-attachments/assets/5243f1f9-9869-4f48-b74b-ccac38bf41c8" />

