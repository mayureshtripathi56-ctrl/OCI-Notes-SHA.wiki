# Custom Security List in Oracle Cloud Infrastructure (OCI)

A **custom security list** is a set of ingress and egress rules created to control network traffic for instances within a subnet in a Virtual Cloud Network (VCN). It makes it easier to manage and troubleshoot network access by keeping the required rules in a separate security list.

A VCN automatically includes a **default security list**. Creating a separate custom security list allows the original default list to remain unchanged and available as a reference. If required, it can later be associated with a subnet again to restore its original access rules. This is a manual configuration change, not an automatic recovery mechanism.

In this lab, a custom security list named `custom_sl` is created, attached to the **public subnet** of `hub_vcn`, and configured with specific ingress and egress rules. Finally, the **default security list is removed from the public subnet association** without deleting the default security list from the VCN.

**Lab configuration**

| Resource | Name / value |
|---|---|
| Compartment | `networkcompartment` |
| VCN | `hub_vcn` |
| VCN IPv4 CIDR | `10.0.0.0/16` |
| Public subnet | `public subnet-hub_vcn` — `10.0.0.0/24` |
| Private subnet (existing) | `private subnet-hub_vcn` — `10.0.1.0/24` |
| Custom security list | `custom_sl` |

## How to Create and Attach a Custom Security List

**Step 1: Open the Networking service**

Sign in to the OCI Console. Open the **navigation (hamburger) menu** and select **Networking**.

![Step 1 - Open Networking in the OCI Console](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-01.png)

**Step 2: Open Virtual Cloud Networks**

Under **Networking**, select **Virtual cloud networks**.

![Step 2 - Open Virtual Cloud Networks](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-02.png)

**Step 3: Select the compartment and VCN**

On the **Virtual Cloud Networks** page, select the appropriate compartment. In this lab, the compartment is `networkcompartment`. From the list of VCNs, open **`hub_vcn`**.

![Step 3 - Select networkcompartment and hub_vcn](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-03.png)

**Step 4: Open Security Lists for the VCN**

On the **`hub_vcn`** details page, select the **Security** tab. Under **Security Lists**, select **Create Security List**.

![Step 4 - Open VCN Security and select Create Security List](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-09.png)

**Step 5: Create the custom security list**

The **Create Security List** page opens. Enter the required information:

- **Name:** `custom_sl`
- **Create in Compartment:** `networkcompartment`
- **Allow Rules for Ingress:** Leave empty for now.
- **Allow Rules for Egress:** Leave empty for now.

The ingress and egress rules will be added later in this lab. Select **Create Security List**.

![Step 5a - Custom security list creation form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-10.png)

![Step 5b - Enter the custom_sl name and create](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-11.png)

After creation, verify that **`custom_sl`** appears in the list and its status is **Available**.

![Step 5c - Verify the custom security list was created](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-12.png)

**Step 6: Open the Subnets tab**

Return to the **`hub_vcn`** page and select **Subnets**.

![Step 6 - Navigate to Subnets](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-13.png)

**Step 7: Select the public subnet**

From the list of subnets, open **`public subnet-hub_vcn`**, which uses the CIDR block `10.0.0.0/24`.

![Step 7 - Open the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-14.png)

**Step 8: Open the subnet Security tab**

On the public subnet's details page, select **Security** to view the security lists currently associated with this subnet.

![Step 8 - Open the subnet Security tab](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-16.png)

**Step 9: Add a security list to the subnet**

Under **Security Lists**, select **Add Security List**.

![Step 9 - Select Add Security List](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-17.png)

**Step 10: Select and attach the custom security list**

In the **Add Security List** window, select:

- **Security List Compartment:** `networkcompartment`
- **Security List:** `custom_sl`

Select **Add Security List** to attach it to the public subnet.

![Step 10 - Choose custom_sl and attach it to the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-19.png)

**Step 11: Verify the attachment**

The public subnet's **Security Lists** section now shows **`custom_sl`** along with the **Default Security List for hub_vcn**. At this point, both security lists are associated with the public subnet. The default list will be removed from the subnet only after the custom list has been configured.

![Step 11 - Custom security list attached to the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-20.png)

## Define the Custom Security Rules

**Step 1: Open the custom security list**

From the public subnet's **Security Lists** section, select **`custom_sl`** to open its details page.

**Step 2: Open Security rules**

On the **`custom_sl`** details page, select the **Security rules** tab. This page contains separate sections for **Ingress Rules** (incoming traffic) and **Egress Rules** (outgoing traffic).

![Security rules - Open Security rules tab](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-21.png)

**Step 3: Add ingress rules**

Under **Ingress Rules**, select **Add Ingress Rules**.

![Step 3 - Select Add Ingress Rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-22.png)

**Step 4: Configure the three ingress rules**

Add the following rules one by one. Leave **Stateless** switched **off** so the rules remain **stateful**.

**Ingress Rule 1 — Allow SSH from your own public IP**

| Field | Value |
|---|---|
| Source Type | `CIDR` |
| Source CIDR | `223.191.69.73/32` (public IP shown in the lab) |
| IP Protocol | `TCP` |
| Source Port Range | All (leave blank) |
| Destination Port Range | `22` |
| Stateless | Off |

This rule allows SSH access from the specified **single public IPv4 address**. `/32` identifies one exact IP address. Replace the example address with **your current public IP address** when performing the lab.

Select **Add Ingress Rules** to save it.

![Ingress Rule 1 - TCP port 22 from own public IP](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-23.png)

**Ingress Rule 2 — Allow SSH from the public subnet CIDR**

| Field | Value |
|---|---|
| Source Type | `CIDR` |
| Source CIDR | `10.0.0.0/24` |
| IP Protocol | `TCP` |
| Source Port Range | All (leave blank) |
| Destination Port Range | `22` |
| Stateless | Off |

This rule permits TCP traffic on SSH port **22** from instances using IP addresses in the public subnet's CIDR range. Select **Add Ingress Rules**.

![Ingress Rule 2 - TCP port 22 from 10.0.0.0/24](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-24.png)

**Ingress Rule 3 — Allow ICMP from the public subnet CIDR**

| Field | Value |
|---|---|
| Source Type | `CIDR` |
| Source CIDR | `10.0.0.0/24` |
| IP Protocol | `ICMP` |
| Type and Code | All (leave blank) |
| Stateless | Off |

This rule allows **ICMP traffic of all types and codes** from `10.0.0.0/24`. ICMP is used for network diagnostics, including `ping`, and for certain network error messages. Select **Add Ingress Rules**.

![Ingress Rule 3 - ICMP from 10.0.0.0/24](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-25.png)

**Step 5: Add the egress rule**

Scroll to **Egress Rules** and select **Add Egress Rules**.

![Step 5 - Select Add Egress Rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-26.png)

Configure the rule as shown below:

| Field | Value |
|---|---|
| Destination Type | `CIDR` |
| Destination CIDR | `0.0.0.0/0` |
| IP Protocol | `All Protocols` |
| Stateless | Off |

The destination `0.0.0.0/0` represents **all IPv4 addresses**. This rule permits outbound traffic using all protocols to any IPv4 destination **that is otherwise reachable through the network's routing configuration**. It does not, by itself, create an internet connection or allow unrestricted incoming connections.

Select **Add Egress Rules** to save the rule.

![Step 5 - Allow outbound traffic to 0.0.0.0/0 for all protocols](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-27.png)

**Step 6: Verify the ingress and egress rules**

The completed **Ingress Rules** section shows three stateful rules:

| Source CIDR | Protocol | Destination port / ICMP setting | Purpose |
|---|---|---|---|
| `223.191.69.73/32` | TCP | `22` | SSH from the lab's public IP |
| `10.0.0.0/24` | TCP | `22` | SSH from the public subnet |
| `10.0.0.0/24` | ICMP | All types and codes | ICMP from the public subnet |

![Step 6a - Completed ingress rules](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-28.png)

The completed **Egress Rules** section shows one stateful rule allowing **All Protocols** to **`0.0.0.0/0`**.

![Step 6b - Completed egress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-29.png)

**Step 7: Remove the default security list from the public subnet**

Return to **`hub_vcn` → Subnets → `public subnet-hub_vcn` → Security**. The page currently shows both **`custom_sl`** and **Default Security List for hub_vcn**.

After verifying that the custom security list contains the required rules, select the **three-dot menu** on the **Default Security List for hub_vcn** row.

![Step 7a - Open the menu for the default security list](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-30.png)

Select **Remove**.

![Step 7b - Choose Remove](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-31.png)

In the confirmation window, verify that the message refers to the **default security list** and **`public subnet-hub_vcn`**, then select **Remove** to confirm.

![Step 7c - Confirm removing the default security list from the subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/csl-32.png)

The public subnet now uses **`custom_sl`** as its associated security list. The original **Default Security List for hub_vcn** still exists under the VCN and can be associated with the subnet again if required.

**Important:** A subnet must have at least one security list associated with it. When multiple security lists are attached to a subnet, traffic is allowed if a matching rule in any associated list permits it. Also, the operating system's own firewall can affect connectivity. Always verify the custom rules before removing an existing association, especially when accessing servers remotely through SSH.
