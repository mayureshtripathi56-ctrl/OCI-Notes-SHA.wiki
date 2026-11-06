# Security Lists in Oracle Cloud Infrastructure (OCI) Networking

A Security List is an important networking security component in Oracle Cloud Infrastructure (OCI). It controls which network traffic is allowed to enter or leave the resources within a subnet.

To understand Security Lists, we first need to understand VCNs, subnets, and Bastion Servers.

---

**1. Virtual Cloud Network (VCN)**

A **Virtual Cloud Network (VCN)** is a private virtual network created within Oracle Cloud Infrastructure.

It provides a networking environment where cloud resources, such as compute instances and databases, can communicate with one another.

A VCN is created using a defined IP address range called a **CIDR (Classless Inter-Domain Routing) block**.

**Example:**

Suppose an organization creates a VCN with the following configuration:

- VCN Name: `hub_vcn`
- CIDR Block: `10.0.0.0/16`

The organization can divide this VCN into multiple smaller networks called **subnets**.

These subnets help organize resources and control their network connectivity.

---

**2. Public Subnet and Private Subnet**

A subnet is a smaller network created within a VCN.

In OCI, subnets are categorized as Public Subnets or Private Subnets.

**Public Subnet**

A Public Subnet allows resources to have public IP addresses so they can communicate directly with the internet when the required networking configuration permits it.

**Example:**

A web server or Bastion Server can be placed in a Public Subnet.

- Subnet Name: `public_subnet`
- CIDR Block: `10.0.1.0/24`

A server in this subnet can be accessed through its public IP address when the necessary connectivity and security rules are configured.

**Private Subnet**

A Private Subnet does not allow resources to have public IP addresses.

Resources in a Private Subnet cannot be accessed directly from the public internet.

**Example:**

An application server or database server can be placed in a Private Subnet.

- Subnet Name: `private_subnet`
- CIDR Block: `10.0.2.0/24`

These resources communicate using private IP addresses and can be accessed through an authorized network path, such as a Bastion Server.

**Difference between Public and Private Subnets**

| Public Subnet | Private Subnet |
|---|---|
| Resources can have public IP addresses. | Resources cannot have public IP addresses. |
| Can support direct internet connectivity. | Does not support direct access from the public internet. |
| Example: Public-facing Web Server or Bastion Server. | Example: Application Server or Database Server. |

---

**3. Bastion Server (Jump Server)**

A **Bastion Server**, also called a **Jump Server**, is a server used as an intermediate point to securely access other servers within a private network.

It is commonly placed in a Public Subnet and provides an authorized access path to servers located in a Private Subnet.

**Example:**

Suppose a VCN contains two servers:

1. Bastion Server in the Public Subnet.
2. Application Server in the Private Subnet.

The administrator first connects to the Bastion Server and then uses it to connect to the Application Server through its private IP address.

**Network Structure:**

```text
                  OCI VCN (10.0.0.0/16)
     +-------------------------------------------+
     |                                           |
     |     Public Subnet (10.0.1.0/24)           |
     |     +-------------------------------+     |
User ------>  Bastion Server (Jump Server) |     |
     |     +---------------+---------------+     |
     |                     |                     |
     |                     | Private Connection  |
     |                     v                     |
     |     Private Subnet (10.0.2.0/24)          |
     |     +-------------------------------+     |
     |     |      Application Server       |     |
     |     +-------------------------------+     |
     |                                           |
     +-------------------------------------------+
```

The Application Server remains in the Private Subnet without requiring a public IP address.

The connections must be permitted by the applicable network security rules.

---

**4. Understanding Security Lists Through an Apartment Analogy**

Consider two persons living in two separate apartments within the same residential society.

- **Person A** lives in **Apartment A**.
- **Person B** lives in **Apartment B**.

Both apartments have their own entrance and exit permissions.

Suppose Person A wants to visit Person B at Apartment B.

For the visit to happen:

1. Apartment A must allow Person A to go out.
2. Apartment B must allow Person A to enter.

If either permission is missing, the visit cannot happen.

Similarly, if Person B wants to visit Person A:

1. Apartment B must allow Person B to go out.
2. Apartment A must allow Person B to enter.

**Schematic Diagram:**

```mermaid
flowchart LR
    subgraph A["Apartment A"]
        PA["Person A"]
        EA["Exit Permission A"]
        IA["Entry Permission A"]
    end

    subgraph B["Apartment B"]
        PB["Person B"]
        EB["Exit Permission B"]
        IB["Entry Permission B"]
    end

    PA --> EA
    EA -->|"A visits B"| IB
    IB --> PB

    PB --> EB
    EB -->|"B visits A"| IA
    IA --> PA

    style A fill:#e8f2ff,stroke:#2563eb,stroke-width:2px
    style B fill:#fff2df,stroke:#d97706,stroke-width:2px
```

**How does this relate to OCI Security Lists?**

In this analogy:

| Apartment Example | OCI Networking |
|---|---|
| Residential Society | VCN |
| Apartment A | Subnet A |
| Apartment B | Subnet B |
| Person A and Person B | Network Resources |
| Permission to enter | Ingress Rule |
| Permission to exit | Egress Rule |
| Entry and Exit Rules | Security List |

**Example:**

Suppose Server A is located in Subnet A and Server B is located in Subnet B.

If Server A wants to initiate communication with Server B:

- Subnet A must have an **Egress Rule** allowing the outgoing traffic.
- Subnet B must have an **Ingress Rule** allowing the incoming traffic.

For Server B to initiate a separate connection to Server A, the corresponding Egress and Ingress permissions are required in the opposite direction.

This example explains how network traffic permissions work between two subnets.

For stateful connections, response traffic is automatically allowed. Therefore, separate reverse-direction rules are not required merely for the response to an established permitted connection.

---

**5. Security List in OCI**

A **Security List** is a collection of virtual firewall rules used to control incoming and outgoing network traffic for resources within a subnet.

Security Lists are created within a VCN and associated with subnets.

The rules apply to the network interfaces of resources in the associated subnet.

A VCN automatically includes a default Security List, and custom Security Lists can also be created.

Security Lists primarily contain two types of rules:

**A. Ingress Rules (Incoming Traffic)**

Ingress Rules define which incoming network traffic is allowed to reach resources within a subnet.

**Example:**

Suppose an administrator wants to connect to a Linux server using SSH.

An Ingress Rule can be configured with:

| Parameter | Value |
|---|---|
| Source CIDR | `203.0.113.10/32` |
| IP Protocol | TCP |
| Destination Port | 22 |
| Description | Allow SSH access from an authorized IP |

**Explanation:**

- `203.0.113.10/32` represents one example IP address.
- TCP is the protocol used for SSH communication.
- Port 22 is the default SSH port.

This rule allows SSH traffic from the specified source IP address.

**B. Egress Rules (Outgoing Traffic)**

Egress Rules define which outgoing network traffic is allowed to leave resources within a subnet.

**Example:**

Suppose a server needs to initiate HTTPS connections to external services.

An Egress Rule can be configured with:

| Parameter | Value |
|---|---|
| Destination CIDR | `0.0.0.0/0` |
| IP Protocol | TCP |
| Destination Port | 443 |
| Description | Allow outgoing HTTPS traffic |

**Explanation:**

- `0.0.0.0/0` represents all IPv4 addresses.
- TCP is the protocol used for the connection.
- Port 443 is commonly used for HTTPS.

This rule permits outgoing HTTPS traffic to any IPv4 destination. Actual connectivity also depends on an available network route.

**Contents of a Security List Rule**

A Security List rule contains the following important fields:

| Field | Description |
|---|---|
| Source | IP address or CIDR range from which incoming traffic originates. |
| Destination | IP address or CIDR range to which outgoing traffic is sent. |
| IP Protocol | Specifies the protocol, such as TCP, UDP, or ICMP. |
| Source Port Range | Specifies the originating port or port range for TCP/UDP traffic. |
| Destination Port Range | Specifies the destination port or port range for TCP/UDP traffic. |
| Stateful / Stateless | Determines whether return traffic is automatically tracked and allowed. |
| Description | Optional explanation of the rule's purpose. |

**Types of Protocols Used in Security Lists**

A protocol is a set of rules that determines how data is transmitted between devices over a network.

In OCI Security Lists, the following protocols are commonly used to control network traffic.

**1. TCP (Transmission Control Protocol)**

TCP is a connection-oriented protocol that provides reliable and ordered delivery of data.

It is commonly used when accurate delivery of information is important.

**Examples:**
- SSH – Port 22 (remote server access)
- HTTP – Port 80 (web traffic)
- HTTPS – Port 443 (secure web traffic)
- RDP – Port 3389 (remote Windows access)

**2. UDP (User Datagram Protocol)**

UDP is a connectionless protocol that sends data without guaranteeing delivery or maintaining its order.

It is commonly used where low delay is more important than guaranteed delivery.

**Examples:**
- DNS – Port 53 (domain name resolution)
- DHCP – Ports 67 and 68 (automatic IP address assignment)
- Video conferencing and online gaming

**3. ICMP (Internet Control Message Protocol)**

ICMP is used to exchange network diagnostic and error messages.

It helps check network connectivity and identify network-related problems.

**Examples:**
- Ping – Checks whether a network destination is reachable.
- Destination Unreachable – Indicates that a packet cannot reach its destination.

ICMP uses message types and codes instead of TCP or UDP port numbers.

**4. All Protocols**

The **All Protocols** option allows traffic using any supported IP protocol when it matches the other conditions of the Security List rule.

**Example:**

An Egress Rule with:
- Destination CIDR: `10.0.2.0/24`
- IP Protocol: All Protocols

This permits outgoing IP traffic of all protocol types to the specified subnet.

**Important:** Allowing all protocols provides broader access and should only be used when necessary.

**Summary**

| Protocol | Main Purpose | Examples |
|---|---|---|
| TCP | Reliable data transmission | SSH, HTTP, HTTPS, RDP |
| UDP | Low-delay data transmission | DNS, DHCP, Video Calls |
| ICMP | Network diagnostics and error reporting | Ping, Destination Unreachable |
| All Protocols | Allows all IP protocol types | Broad network communication |

**Stateful and Stateless Rules**

**Stateful Rule:**

A Stateful Rule automatically allows the return traffic for an established connection that was permitted by the rule.

For example, if a server initiates an HTTPS connection using an allowed stateful Egress Rule, the corresponding response traffic is automatically permitted.

**Stateless Rule:**

A Stateless Rule does not automatically track and allow return traffic.

The required traffic must be explicitly permitted by the applicable rules in each direction.

**Important Points**

- Security Lists control network traffic at the subnet level.
- Ingress Rules control incoming traffic.
- Egress Rules control outgoing traffic.
- Security List rules permit matching traffic; traffic that is not permitted by an applicable security rule is denied by default.
- Multiple Security Lists can be associated with a subnet, and their allowed traffic rules are evaluated together.
- Security Lists control whether traffic is permitted; they do not create network connectivity or routing on their own.

**Example: Communication Between a Bastion Server and a Private Server**

Consider the following network configuration:

| Resource | Subnet | Private IP |
|---|---|---|
| Bastion Server | Public Subnet | `10.0.1.10` |
| Application Server | Private Subnet | `10.0.2.10` |

The administrator wants to connect from the Bastion Server to the Application Server using SSH.

For this connection, the following stateful rules can be configured:

**Public Subnet — Egress Rule**

- Destination: `10.0.2.10/32`
- Protocol: TCP
- Destination Port: 22

**Private Subnet — Ingress Rule**

- Source: `10.0.1.10/32`
- Protocol: TCP
- Destination Port: 22

These rules allow the Bastion Server to initiate an SSH connection to the Application Server, assuming the remaining network configuration permits connectivity.

Because the rules are stateful, the corresponding response traffic is automatically allowed.

This demonstrates how Security Lists help control communication between resources in Public and Private Subnets.

---

**Conclusion**

A VCN provides the virtual networking environment, while Public and Private Subnets organize resources according to their connectivity requirements.

A Bastion Server provides an authorized intermediate access point for private servers.

Security Lists protect network resources by defining which incoming and outgoing traffic is permitted through Ingress and Egress Rules.

Just as apartment entry and exit permissions control movement between two homes, Security Lists control the permitted flow of network traffic between cloud resources.