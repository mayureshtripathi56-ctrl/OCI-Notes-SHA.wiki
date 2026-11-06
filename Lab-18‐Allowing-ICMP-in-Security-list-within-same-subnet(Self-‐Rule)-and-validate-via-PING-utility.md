# OCI Security List – Testing ICMP Connectivity Between Two Servers

A **security list** is a virtual firewall in Oracle Cloud Infrastructure (OCI) that controls which network traffic is allowed to enter and leave resources in a subnet. Security lists are **associated with subnets**, and their rules are enforced on the virtual network interfaces (VNICs) of the resources in those subnets.

A default security list is created automatically with each Virtual Cloud Network (VCN). Custom security lists can also be created and associated with subnets to meet specific network requirements. **This lab uses the default security list only to test connectivity.**

**Lab environment**

Both servers are running in the **same public subnet** of the VCN `hub_vcn`.

| Component | Details |
|---|---|
| VCN | `hub_vcn` — `10.0.0.0/16` |
| Public subnet | `public subnet-hub_vcn` — `10.0.0.0/24` |
| VCN compartment | `networkcompartment` |
| Instance compartment | `ComputeandStorage` |
| Server 1 | `bastion1` — Private IP `10.0.0.100`, Public IP `129.153.5.64` |
| Server 2 | `amazonserver` — Private IP `10.0.0.57`, Public IP `129.80.213.66` |
| Connection tool | PuTTY using SSH on port `22`, with username `opc` |
| Connectivity test | `ping` using **ICMP** (Internet Control Message Protocol) |

Connectivity is examined under four conditions:

1. Default ingress rules and the existing egress rule changed to **stateless**.
2. ICMP allowed in ingress while the existing allow-all egress rule remains.
3. Egress rule deleted while ICMP ingress is allowed.
4. ICMP allowed in both ingress and egress.

**Navigate to the security rules**

**Step 1.** In the OCI Console, open **Virtual Cloud Networks**, choose the correct compartment, and select `hub_vcn`.

![Step 1 – Select hub_vcn from Virtual Cloud Networks](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-01.png)

**Step 2.** On the `hub_vcn` details page, open the **Subnets** tab.

![Step 2 – Open the Subnets tab](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-02.png)

**Step 3.** From the list of subnets, select **`public subnet-hub_vcn`**, which has the CIDR block `10.0.0.0/24`.

![Step 3 – Select the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-03.png)

**Step 4.** On the public subnet page, select **Security**.

![Step 4 – Open Security in the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-04.png)

**Step 5.** Under **Security Lists**, open **Default Security List for hub_vcn**.

![Step 5 – Open the default security list](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-05.png)

**Step 6.** Open **Security rules** to view the ingress and egress rules associated with this security list.

![Step 6 – Open Security rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-06.png)

**Understand the existing security rules**

**Ingress rules** control traffic arriving at a server or instance. The default list shown in the lab contains:

- **TCP, destination port 22, source `0.0.0.0/0`:** Allows incoming SSH connections from any IPv4 address.
- **ICMP Type 3, Code 4, source `0.0.0.0/0`:** Allows *Destination Unreachable – Fragmentation Needed* messages, which are used for Path MTU Discovery.
- **ICMP Type 3, source `10.0.0.0/16`:** Allows Destination Unreachable error messages originating within the VCN.

`0.0.0.0/0` means **all IPv4 addresses**. It does not mean that every protocol is automatically allowed; the protocol and any additional rule conditions still apply. The existing ICMP Type 3 rules **do not permit ICMP Echo Requests (ping)**.

![Default ingress rules – SSH and ICMP error-message rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-07.png)

**Egress rules** control traffic leaving an instance. The default egress rule shown here has destination `0.0.0.0/0` with **All Protocols**, allowing outbound traffic to any IPv4 destination. By default, this rule is **stateful**, meaning reply traffic for an allowed outgoing connection is automatically permitted.

![Default egress rule – All Protocols to all IPv4 destinations](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-08.png)

**Stateful and stateless rules:** A *stateful* rule tracks permitted traffic and automatically allows its responses. A *stateless* rule does not automatically permit response traffic; a matching rule is needed in the opposite direction.

**Connect to both servers using PuTTY**

**Step 1.** Open **Compute → Instances** and select the `ComputeandStorage` compartment. Identify the public IP addresses of `bastion1` and `amazonserver`.

![Locate the public IP addresses of bastion1 and amazonserver](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-09.png)

**Step 2.** Open two PuTTY sessions. Enter `129.153.5.64` for `bastion1` and `129.80.213.66` for `amazonserver`, using SSH port `22` and the respective configured private keys.

![Enter each server public IP address in PuTTY](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-10.png)

**Step 3.** Sign in as `opc` to both servers. Keep the two terminal sessions open for the four connectivity tests.

![Both servers logged in through PuTTY](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-11.png)

**Condition 1 – Default ingress and modified default egress**

**Step 1.** After logging in, switch to the root account on each server:

```bash
sudo su - root
```

![Switch to root on both servers](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-12.png)

**Step 2.** Check each server's private IP address:

```bash
hostname -i
```

The lab displays `10.0.0.100` for `bastion1` and `10.0.0.57` for `amazonserver`. The command contains a space between `hostname` and `-i`.

![Verify private IP addresses using hostname -i](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-13.png)

**Step 3.** Return to the default security list's **Egress Rules** section. Select the existing **All Protocols** rule and open **Actions → Edit**.

![Select Actions for the default egress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-14.png)

![Choose Edit for the default egress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-15.png)

Enable **Stateless**, leave the destination CIDR `0.0.0.0/0` and IP protocol **All Protocols** unchanged, then select **Save changes**.

![Enable Stateless for the existing egress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-16.png)

> **Important:** The original default egress rule is stateful. Turning on **Stateless** is an intentional modification for this test; it is not the untouched default configuration.

**Step 4.** Test connectivity from each server to the other server's **private IP address**:

On `bastion1`:

```bash
ping 10.0.0.57
```

On `amazonserver`:

```bash
ping 10.0.0.100
```

![Ping attempts without successful replies under the first test condition](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-17.png)

**Observation:** No ping replies are received. The default ingress rules do not allow ICMP Echo Requests, and the modified stateless egress rule does not automatically allow responses.

**Condition 2 – Allow ICMP ingress with the existing egress rule**

**Step 1.** In **Ingress Rules**, remove the two existing ICMP Type 3 rules for this controlled lab test, leaving the SSH rule in place.

![Select the two original ICMP ingress rules for removal](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-18.png)

**Step 2.** Select **Add Ingress Rules**.

![Add a new ingress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-19.png)

Configure the new rule as follows:

| Field | Value |
|---|---|
| Stateless | Off (stateful) |
| Source Type | CIDR |
| Source CIDR | `0.0.0.0/0` |
| IP Protocol | ICMP |
| Type and Code | Leave blank (all ICMP types and codes) |

Select **Add Ingress Rules** to save the rule.

![Configure the new ICMP ingress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-20.png)

**Step 3.** Run the same ping commands in both PuTTY sessions:

```bash
# On bastion1
ping 10.0.0.57

# On amazonserver
ping 10.0.0.100
```

![Successful ICMP ping replies on both servers](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-21.png)

**Observation:** Both servers receive ping replies. The new ingress rule allows ICMP traffic, while the existing allow-all egress rule remains available (with **Stateless** enabled from Condition 1).

**Condition 3 – Delete the egress rule**

**Step 1.** Return to **Egress Rules** and remove the existing **All Protocols** egress rule. The ICMP ingress rule from Condition 2 remains configured.

**Step 2.** Run the same ping commands on both servers. Press `Ctrl+C` to stop each test and display the packet statistics.

![Failed ping tests after removal of the egress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-22.png)

**Observation:** Both tests show **100% packet loss**. Without an applicable outgoing rule, new ping requests cannot leave either instance through this security list.

**Condition 4 – Allow ICMP in both ingress and egress**

**Step 1.** In **Egress Rules**, select **Add Egress Rules**.

![Select Add Egress Rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-23.png)

Create the egress rule with these values:

| Field | Value |
|---|---|
| Stateless | Off (stateful) |
| Destination Type | CIDR |
| Destination CIDR | `0.0.0.0/0` |
| IP Protocol | ICMP |
| Type and Code | Leave blank (all ICMP types and codes) |

Select **Add Egress Rules** to save it. The ICMP ingress rule from Condition 2 remains in place.

![Configure ICMP egress traffic for all IPv4 destinations](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-24.png)

**Step 2.** Verify the connection again using the private IPs:

On `bastion1`:

```bash
ping 10.0.0.57
```

On `amazonserver`:

```bash
ping 10.0.0.100
```

Both terminals now show successful ICMP replies.

![ICMP replies received on both servers after adding egress](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-25.png)

Stop the tests with `Ctrl+C` and verify the results. The screenshots show **53 packets transmitted and 53 received** on `bastion1`, and **55 transmitted and 55 received** on `amazonserver` — **0% packet loss on both servers**.

![Final ping statistics confirming zero packet loss](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/security-list-26.png)

**Results**

| Test condition | Ingress configuration | Egress configuration | Observed ping result |
|---|---|---|---|
| 1 | Default rules (no ICMP Echo Request allowance) | Default allow-all rule changed to stateless | No replies |
| 2 | New ICMP allow-all ingress rule | Existing stateless allow-all rule | Successful |
| 3 | ICMP ingress allowed | No egress rule | Failed — 100% packet loss |
| 4 | ICMP ingress allowed | New ICMP egress rule | Successful — 0% packet loss |

The lab demonstrates how changes to **ingress rules, egress rules, and stateful/stateless behavior** affect connectivity between two instances in the same OCI public subnet.

> **Lab note:** Removing the default ICMP error-message rules and using `0.0.0.0/0` for broad ICMP access were done here for testing. In operational environments, retain required diagnostic rules and restrict access to the necessary source and destination networks.
