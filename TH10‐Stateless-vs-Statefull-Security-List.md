
# Stateful and Stateless Security Rules in an OCI VCN

A **security list** in Oracle Cloud Infrastructure (OCI) is a virtual firewall used to control network traffic for instances in a **Virtual Cloud Network (VCN)**.

A security list is associated with a **subnet**, and its rules are enforced on the network interfaces (VNICs) in that subnet.

Security lists contain two types of rules:

- **Ingress Rules:** Control incoming traffic to an instance.
- **Egress Rules:** Control outgoing traffic from an instance.

Each ingress or egress rule can be configured as **Stateful** or **Stateless**.

The main difference is how OCI handles traffic returning in the opposite direction.

## Stateful Security Rules

A **Stateful Security Rule** keeps track of a permitted connection. When traffic is allowed in one direction, OCI automatically recognizes and permits the corresponding response traffic without requiring a separate rule for that response.

This process is known as **Connection Tracking**.

**Example: Accessing an OCI Linux Server Using PuTTY**

Suppose a user connects to an OCI Linux server through PuTTY using SSH.

1. The user's laptop sends an SSH request to the server on **TCP destination port 22**.
2. The **Stateful Ingress Rule** allows the SSH request to enter the server.
3. OCI remembers the connection and automatically allows the response from the server to return to the user's laptop.
4. A separate egress rule is not required for this response.

```text
Laptop                         OCI Linux Server
203.0.113.10                   SSH Port 22

     -------- SSH Request -------->
     <------- SSH Response --------

      Response automatically allowed
         through connection tracking
```

The same principle works in reverse. If a **Stateful Egress Rule** allows an instance to initiate a connection, the corresponding incoming response is automatically permitted.

**Important:** Connection tracking allows the response to an existing permitted connection. It does not automatically permit unrelated new connections.

By default, OCI security rules are **Stateful**.

## Stateless Security Rules

A **Stateless Security Rule** does not track connections.

Each packet is evaluated independently against the applicable security rules.

This means that allowing incoming traffic through an ingress rule does not automatically permit the outgoing response.

**Example: Accessing an OCI Linux Server Using PuTTY**

Consider the same SSH connection, but this time the ingress rule is Stateless.

1. The laptop sends an SSH request to the server on **TCP destination port 22**.
2. The **Stateless Ingress Rule** allows the request to reach the server.
3. The server sends a response to the laptop.
4. OCI does not automatically permit that response because the connection is not tracked.
5. A matching **Egress Rule** must allow the response traffic.

```text
Laptop                         OCI Linux Server
203.0.113.10                   SSH Port 22

     -------- SSH Request -------->
          Allowed by Ingress

     <------- SSH Response --------
       Requires an Egress Rule
```

For example, the following settings can permit the SSH request and its response:

| Field | Stateless Ingress | Stateless Egress |
|---|---|---|
| Stateless | Enabled | Enabled |
| Source / Destination CIDR | Source: `203.0.113.10/32` | Destination: `203.0.113.10/32` |
| IP Protocol | TCP | TCP |
| Source Port Range | All | 22 |
| Destination Port Range | 22 | Client's temporary port range, e.g. 1024-65535 |

When a laptop initiates SSH, it generally uses a temporary source port.

For example:

- SSH Request: Laptop port `55000` → Server port `22`
- SSH Response: Server port `22` → Laptop port `55000`

This explains why the **source port** and **destination port** settings differ between the ingress and egress rules.

**Important:** A matching egress rule may already exist. For example, OCI's default security list contains an egress rule allowing all outbound traffic. Therefore, a Stateless Ingress Rule may still work without creating an additional egress rule if the existing rule already permits the response.

## Stateful and Stateless Options in OCI Console

To view the security rule settings:

1. Open **Networking → Virtual Cloud Networks**.
2. Select the required VCN.
3. Open **Security Lists**.
4. Select the relevant security list.
5. Choose **Add Ingress Rules** or **Add Egress Rules**.

**Ingress Rule Configuration**

![OCI Ingress Rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-security-list-ingress.png)

In the Ingress Rule screen:

- **Stateless:** Determines whether connection tracking is disabled.
- **Source Type:** Specifies the type of traffic source.
- **Source CIDR:** Defines the IP address or network from which incoming traffic is permitted.
- **IP Protocol:** Defines the protocol, such as TCP, UDP or ICMP.
- **Source Port Range:** Defines the permitted source ports.
- **Destination Port Range:** Defines the permitted destination ports.
- **Description:** Provides information about the rule.

In the screenshot, the highlighted **Stateless switch is OFF**. Therefore, the new ingress rule is **Stateful**.

To create a **Stateless Ingress Rule**, turn the switch ON.

**Egress Rule Configuration**

![OCI Egress Rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-security-list-egress.png)

In the Egress Rule screen:

- **Stateless:** Determines whether connection tracking is disabled.
- **Destination Type:** Specifies the type of traffic destination.
- **Destination CIDR:** Defines the IP address or network to which outgoing traffic is permitted.
- **IP Protocol:** Defines the protocol used for outgoing traffic.
- **Source Port Range:** Defines the permitted source ports.
- **Destination Port Range:** Defines the permitted destination ports.
- **Description:** Provides information about the rule.

In the screenshot, the highlighted **Stateless switch is OFF**. Therefore, the new egress rule is **Stateful**.

To create a **Stateless Egress Rule**, turn the switch ON.

**Note:** In both screenshots, the source and destination port range fields are blank. This means all TCP ports are allowed for the specified CIDR and protocol. For SSH ingress access, destination port `22` should be specified instead of allowing all ports.

## Difference Between Stateful and Stateless Rules

| Feature | Stateful | Stateless |
|---|---|---|
| Connection Tracking | Yes | No |
| Remembers Connections | Yes | No |
| Response Traffic | Automatically permitted for a tracked connection | Must match an applicable rule in the opposite direction |
| Separate Rule for Response | Not required | Required unless an existing rule already permits it |
| Configuration | Simpler | Requires careful configuration |
| Common Use | SSH and typical application connections | High-volume traffic and explicit directional control |

**Important Points**

- By default, OCI security list rules are Stateful.
- Both ingress and egress rules can be configured as Stateless.
- If traffic matches both a Stateful and Stateless rule in the same direction, the **Stateless Rule takes precedence**, and the connection is not tracked.
- Security list permissions do not override network routing or operating-system firewall restrictions.
- For Stateless traffic involving endpoints outside the VCN, Oracle recommends permitting **ICMP Type 3, Code 4** ingress messages to support Path MTU Discovery.

**Summary**

A **Stateful Rule** remembers a permitted connection and automatically allows its response.

A **Stateless Rule** does not remember the connection. Incoming and outgoing traffic must each be permitted by applicable security rules.
