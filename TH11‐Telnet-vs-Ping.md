# Ping vs Telnet Commands in Linux (OCI Networking)

`ping` and `telnet` are commonly used to troubleshoot network connectivity between Linux servers. Both commands can be run in a Linux terminal opened through **PuTTY**, but they test different aspects of a connection.

- **Ping** checks whether a destination responds to an ICMP Echo Request.
- **Telnet**, when used with an IP address and port number, can check whether a TCP connection to that port can be established.

PuTTY is the terminal application used to access the Linux server. The commands themselves run **inside the Linux server**, not on the Windows computer.

## Example Network

Consider two OCI Linux instances located in the same public subnet of a VCN.

| Instance | Private IP Address | Subnet CIDR |
|---|---|---|
| `bastion1` | `10.0.0.10` | `10.0.0.0/24` |
| `amazonserver` | `10.0.0.20` | `10.0.0.0/24` |

These IP addresses are **illustrative examples**. Use the actual private IP addresses shown in the OCI Console for the lab.

```text
                  OCI Virtual Cloud Network (VCN)
                          10.0.0.0/16
                               |
                    Public Subnet: 10.0.0.0/24
                               |
                +--------------+--------------+
                |                             |
          bastion1                        amazonserver
          10.0.0.10                       10.0.0.20
                |                             |
                +------ Network traffic -----+
```

When testing communication between instances within the same VCN, their **private IP addresses** are generally used.

## Ping Command

The `ping` command tests whether a destination responds to network-level ICMP messages. It sends an **ICMP Echo Request (Type 8)** and waits for an **ICMP Echo Reply (Type 0)**.

**Syntax:**

```bash
ping <destination-ip>
```

**Example: Ping amazonserver from bastion1**

1. Log in to `bastion1` using PuTTY.
2. Run:

   ```bash
   ping -c 4 10.0.0.20
   ```

   The `-c 4` option sends four Echo Requests and then stops automatically. Without it, a typical Linux `ping` continues until stopped with **Ctrl+C**.

**Example of a successful result:**

```text
64 bytes from 10.0.0.20: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 10.0.0.20: icmp_seq=2 ttl=64 time=0.6 ms
64 bytes from 10.0.0.20: icmp_seq=3 ttl=64 time=0.4 ms
64 bytes from 10.0.0.20: icmp_seq=4 ttl=64 time=0.5 ms

4 packets transmitted, 4 received, 0% packet loss
```

**Understanding the output:**

- `64 bytes`: Size of the received response shown by `ping`.
- `icmp_seq`: Sequence number of the Echo Request/Reply.
- `ttl`: Time To Live value remaining in the received packet.
- `time`: Round-trip time between sending the request and receiving the reply.
- `0% packet loss`: All four requests received replies.

If the request is blocked or no reply returns, the result may instead show **100% packet loss**. This does **not** prove that the destination server is turned off: ICMP may be blocked by an OCI security rule, an operating-system firewall, or another part of the network.

**How the traffic flows:**

```text
bastion1 (10.0.0.10)              amazonserver (10.0.0.20)
        |                                    |
        |----- ICMP Echo Request (8) ------->|
        |<----- ICMP Echo Reply (0) ---------|
        |                                    |
```

Ping uses the **ICMP protocol**. It does **not** test TCP port 22, port 80, or any other application port.

## Telnet Command

The `telnet` command is traditionally a remote terminal client, but it is also useful as a basic test of **TCP port connectivity**. When a destination IP address and port are supplied, it attempts to establish a TCP connection to that port.

**Syntax:**

```bash
telnet <destination-ip> <port-number>
```

**Example: Test SSH port 22 on amazonserver from bastion1**

1. Log in to `bastion1` through PuTTY.
2. Run:

   ```bash
   telnet 10.0.0.20 22
   ```

**Example of a successful result:**

```text
Trying 10.0.0.20...
Connected to 10.0.0.20.
Escape character is '^]'.
```

An SSH server might also display a line starting with `SSH-2.0-`, or it might close the Telnet session. The exact output varies.

The message **Connected to** shows that a TCP connection to port `22` was established. It does **not** mean that SSH login or authentication has succeeded.

**How the traffic flows:**

```text
bastion1 (10.0.0.10)              amazonserver (10.0.0.20)
        |                                    |
        |----- TCP connection to port 22 --->|
        |<---- TCP connection response ------|
        |                                    |
```

**Example: Test a web-server port**

```bash
telnet 10.0.0.20 80
```

This checks whether a TCP connection to **port 80 (HTTP)** can be established. It will succeed only if the network permits the connection and a service is listening on the port.

**Common unsuccessful results:**

```text
Trying 10.0.0.20...
telnet: connect to address 10.0.0.20: Connection refused
```

**Connection refused** commonly means that the destination is reachable but the TCP connection was rejected, such as when no service is listening or a firewall actively rejects the connection.

```text
Trying 10.0.0.20...
telnet: connect to address 10.0.0.20: Connection timed out
```

**Connection timed out** means the TCP connection was not established within the allowed time. Possible causes include a security rule dropping traffic, a host firewall, a routing problem, or an unavailable destination. The message alone cannot identify the exact cause.

To exit an interactive Telnet session, press **Ctrl+]**, then enter `quit`. If the remote side has already closed the connection, Telnet may exit automatically.

If the `telnet` command is not installed, it can be installed on Oracle Linux using either of the following commands, provided the required package repository is enabled:

**Using DNF:**

```bash
sudo dnf install -y telnet
```

**Using YUM:**

```bash
yum install telnet
```

Run the YUM command as `root`, or use `sudo yum install telnet` from a user account with sudo privileges.

**Security note:** Telnet is not suitable for secure remote administration because traditional Telnet login traffic is unencrypted. Use **SSH through PuTTY** for actual server administration. Here, `telnet` is used only to test TCP port connectivity.

## Ping vs Telnet

| Feature | Ping | Telnet (port test) |
|---|---|---|
| Main purpose | Check ICMP response from a destination | Check TCP connectivity to a specific port |
| Protocol used | ICMP | TCP |
| Port number required | No | Yes |
| Example | `ping -c 4 10.0.0.20` | `telnet 10.0.0.20 22` |
| Successful result | Echo Replies received | TCP connection established |
| Useful for | Network reachability and response time | Checking access to an application/service port |
| Important limitation | Cannot verify whether an application port is open | Cannot verify ICMP Echo Request connectivity or successful application login |

## Relationship with OCI Security Lists

In OCI, security lists control which traffic can enter and leave instances in a subnet. Ingress rules control incoming traffic, while egress rules control outgoing traffic.

**To allow ping from bastion1 to amazonserver**, an applicable **stateful ingress rule** on the destination (`amazonserver`) can use:

| Setting | Value |
|---|---|
| Stateless | Off (Stateful) |
| Source Type | CIDR |
| Source CIDR | `10.0.0.10/32` |
| IP Protocol | ICMP |
| ICMP Type | `8` (Echo Request) |
| ICMP Code | All / leave unspecified |

The source (`bastion1`) must also be allowed to send ICMP traffic. With OCI's usual default **stateful egress rule allowing all traffic**, this outgoing request is permitted, and tracked response traffic is allowed automatically.

**To allow a TCP connection from bastion1 to port 22 on amazonserver**, an applicable **stateful ingress rule** on `amazonserver` can use:

| Setting | Value |
|---|---|
| Stateless | Off (Stateful) |
| Source Type | CIDR |
| Source CIDR | `10.0.0.10/32` |
| IP Protocol | TCP |
| Source Port Range | All |
| Destination Port Range | `22` |

The source must be permitted to send the TCP request, and the destination must have an SSH service listening on port `22` for the test to succeed.

**Important:** OCI's default security list typically allows SSH ingress on TCP port `22` and permits all egress traffic, but **does not include an ICMP Type 8 ingress rule to allow ping**. Its default ICMP Type 3 rules are for network error messages, not Echo Requests.

If stateless rules are used, corresponding return traffic must also be allowed by applicable rules in the opposite direction. Other controls, such as network security groups (NSGs), host firewalls, and routing, may also affect the results.

## Practical Troubleshooting Examples

**Scenario 1: Telnet to port 22 succeeds, but ping fails.**

The TCP rule permits SSH port `22`, but ICMP Echo Requests might not be allowed. This is possible even when both instances are running and can communicate using SSH.

**Scenario 2: Ping succeeds, but Telnet to port 22 fails.**

ICMP traffic is allowed, but TCP port `22` might be blocked, the SSH service might not be running, or a firewall might be rejecting the connection.

**Scenario 3: Ping from bastion1 to amazonserver succeeds, but ping in the reverse direction fails.**

Stateful rules automatically permit **replies to an existing request**. A new ping initiated by `amazonserver` toward `bastion1` is a separate request and must be allowed by the applicable ingress and egress rules. Allowing one direction does not automatically authorize new connections in the other direction.

**Scenario 4: Ping and Telnet both fail.**

Check the private IP addresses, subnet and route configuration, associated security lists, NSGs, Linux firewall settings, and whether the target service is listening. Do not conclude from these two tests alone that the destination instance is stopped.

## Summary

Use **`ping`** to test ICMP Echo Request/Reply connectivity and observe response times. Use **`telnet <ip> <port>`** to test whether a specific TCP port accepts a connection.

In OCI, the results depend on both the network path and the relevant security rules. **A working ping does not prove that a TCP port is open, and a working TCP port does not prove that ping is permitted.**
