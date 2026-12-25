# Manually configure a Virtual Cloud Network in OCI

This guide builds a Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure with two regional subnets. The public subnet uses an internet gateway. The private subnet has its own route table so that changes to the public internet route do not affect private workloads.

| Resource | Name | IPv4 CIDR | Public IPv4 assignment |
|---|---|---|---|
| VCN | `hub_vcn` | `10.0.0.0/16` | Determined by the subnet |
| Public subnet | `publicsubnet_hub_vcn` | `10.0.0.0/24` | Allowed |
| Private subnet | `privatesubnet_hub_vcn` | `10.0.1.0/24` | Prohibited |

**Before you begin**, select the intended OCI region and confirm that you can manage networking resources in `networkcompartment`. Choose address ranges that avoid overlap with networks you plan to connect.

## 1. Create the VCN manually

A **route table** contains rules that tell OCI where to send traffic based on its destination IP address. Each rule pairs a destination range with a target, also called the next hop.

A **gateway** connects a VCN to another network or service. In this example, the **internet gateway** (`IGW`) connects `hub_vcn` to the public internet.

**How they work together.** When a public instance sends a request to an internet address, the public subnet’s route table directs it to `IGW` using the default route `0.0.0.0/0`. A request to `10.0.1.20` stays inside the VCN because the local route is more specific. In both cases, security rules determine whether the traffic is allowed.

**Step 1.1 — Open Virtual Cloud Networks.** In the OCI Console, go to **Networking → Virtual Cloud Networks**. Select `networkcompartment` and choose **Create VCN**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network1.webp" width="900" alt="Create VCN in the selected compartment"></p>

**Step 1.2 — Define the network.** Enter `hub_vcn` as the name and `10.0.0.0/16` as the IPv4 CIDR block. This range covers `10.0.0.0` through `10.0.255.255`. The prefix `hub_` is a naming convention for this example.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network2.webp" width="900" alt="VCN name and IPv4 address range"></p>

**Step 1.3 — Review the IPv6 options.** This configuration uses IPv4 only. Leave Oracle-allocated IPv6 disabled and the BYOIPv6 and ULA prefix fields empty.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network3.webp" width="900" alt="Optional IPv6 prefixes left empty"></p>

**Step 1.4 — Enable DNS hostnames.** Keep **Use DNS hostnames in this VCN** enabled. Leave the DNS label blank for OCI to generate it from the VCN name. Select **Create VCN**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network4.webp" width="900" alt="DNS settings and Create VCN button"></p>

**Step 1.5 — Verify the VCN.** On the **Details** tab, confirm that the state is **Available** and that the compartment and IPv4 range match the network plan.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network5.png" width="900" alt="Available hub_vcn with IPv4 CIDR 10.0.0.0/16"></p>

## 2. Create the public and private subnets

**Step 2.1 — Open the subnet list.** In `hub_vcn`, select **Subnets**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network6.webp" width="900" alt="Subnets tab on the VCN"></p>

Select **Create Subnet** to configure the public subnet first.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network7.webp" width="900" alt="Create Subnet on the empty subnet list"></p>

**Step 2.2 — Enter the public subnet details.** Set the name to `publicsubnet_hub_vcn`, choose **Regional**, and enter `10.0.0.0/24`. A regional subnet can host instances in any availability domain in the region.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network8.webp" width="900" alt="Public subnet name, regional scope and IPv4 CIDR"></p>

**Step 2.3 — Set public access.** Select **Public Subnet** and keep DNS hostnames enabled. Use the VCN’s default route table and DHCP options for now. Public access allows an instance to receive a public IPv4 address. Direct internet connectivity also requires a public IP, a route to an enabled gateway and suitable security rules.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network9.webp" width="900" alt="Public Subnet access and DNS options"></p>

**Step 2.4 — Create the public subnet.** Keep the default security list for now. Leave resource logging off for this example and select **Create Subnet**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network10.webp" width="900" alt="Public subnet security list and creation button"></p>

**Step 2.5 — Start the private subnet.** Check that the public subnet is **Available** and listed as **Public (Regional)**. Select **Create Subnet** again.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network11.webp" width="900" alt="Available public subnet and option to create the private subnet"></p>

**Step 2.6 — Enter the private subnet details.** Name it `privatesubnet_hub_vcn`. Choose **Regional** and enter `10.0.1.0/24`. The public range ends at `10.0.0.255`, so the two ranges do not overlap.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network12.webp" width="900" alt="Private subnet name and 10.0.1.0/24 address range"></p>

**Step 2.7 — Set private access.** Choose **Private Subnet** to prevent public IPv4 assignment. Keep DNS hostnames enabled and retain the default route table and DHCP options.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network13.webp" width="900" alt="Private Subnet access and default route table"></p>

Review the security list and logging options, then select **Create Subnet**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network14.webp" width="900" alt="Create the private subnet with initial defaults"></p>

**Step 2.8 — Verify both subnets.** Check the **State**, **IPv4 CIDR Block** and **Subnet Access** columns. Both rows should show **Available** with the access types listed in the network plan.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network15.webp" width="900" alt="Both regional subnets with distinct address ranges"></p>

## 3. Create custom security lists for both subnets

A security list defines the incoming and outgoing traffic allowed for network interfaces in its associated subnets. Separate lists let administrators change the public and private rules independently.

**Step 3.1 — Open Security Lists.** In `hub_vcn`, select **Security → Create Security List**. OCI already provides a default list for the VCN.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network16.webp" width="900" alt="Default security list and Create Security List option"></p>

**Step 3.2 — Create the public list.** Enter `custom_sl` in `networkcompartment`. Leave both rule sections empty for now and select **Create Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network17.webp" width="900" alt="Empty custom_sl security list before rules are added"></p>

**Step 3.3 — Open the public subnet.** Return to **Subnets** and select `publicsubnet_hub_vcn`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network18.webp" width="900" alt="Public subnet selected for security list association"></p>

Open **Security** and select **Add Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network19.webp" width="900" alt="Add Security List on the public subnet"></p>

**Step 3.4 — Associate the list.** Select `networkcompartment` and `custom_sl`, then choose **Add Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network20.webp" width="900" alt="Selected custom_sl in the association form"></p>

Confirm that both `custom_sl` and **Default Security List for hub_vcn** appear as **Available**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network21.webp" width="900" alt="Public subnet with both custom and default security lists"></p>

> **Check all applicable rules.** OCI combines permissions from associated security lists and network security groups. A narrower rule in one list cannot cancel broader access granted by another. Review the default list, especially its SSH sources, before exposing an instance to the internet.

**Step 3.5 — Create the private list.** Return to **hub_vcn → Security** and select **Create Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network44.webp" width="900" alt="Create a separate security list for the private subnet"></p>

Enter `custom_sl_private-subnet` in `networkcompartment`. Leave the ingress and egress sections empty and select **Create Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network45.webp" width="900" alt="Private security list name and empty rule sections"></p>

Confirm that `custom_sl_private-subnet` appears as **Available** alongside the public and default lists.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network46.webp" width="900" alt="Three security lists available in hub_vcn"></p>

**Step 3.6 — Associate the private list.** Go to **hub_vcn → Subnets** and open `privatesubnet_hub_vcn`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network42.webp" width="900" alt="Select the private subnet in the VCN"></p>

Under **Security**, choose **Add Security List**. Select `custom_sl_private-subnet` from `networkcompartment` and confirm with **Add Security List**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network43.webp" width="900" alt="Add Security List on the private subnet"></p>

Verify that the private subnet lists both the custom and default security lists. The empty private list contributes no additional permissions. The default list’s rules still apply.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network47.webp" width="900" alt="Private subnet with its custom and default security lists"></p>

## 4. Add ingress and egress rules for the public subnet

**Step 4.1 — Open the public security list.** Under **publicsubnet_hub_vcn → Security**, choose `custom_sl`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network22.webp" width="900" alt="Open custom_sl from the public subnet"></p>

Select **Security rules → Add Ingress Rules**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network23.webp" width="900" alt="Add Ingress Rules on the empty custom list"></p>

**Step 4.2 — Add two ingress rules.** Set the source type to **CIDR**. Leave **Stateless** unchecked for each rule. OCI tracks connections allowed by stateful rules and permits the corresponding replies.

| Source CIDR | Protocol | Source port | Destination port or ICMP type | Purpose |
|---|---|---|---|---|
| `10.0.0.0/24` | TCP | All | Port `22` | SSH connections from this subnet |
| `10.0.0.0/24` | ICMP | — | All types and codes | Diagnostics, including ping |

Save both entries and confirm **Stateless** shows **No**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network24.webp" width="900" alt="Stateful SSH and ICMP ingress from 10.0.0.0/24"></p>

For example, a server at `10.0.0.15` matches the source range when it connects to `10.0.0.30` on TCP port 22. A laptop connecting over the internet uses a different source address. If direct SSH is required, restrict access to the administrator’s trusted public IP with a `/32` prefix and review any broader rules.

**Step 4.3 — Add the egress rule.** Scroll to **Egress Rules** and select **Add Egress Rules**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network25.webp" width="900" alt="Add Egress Rules below the saved ingress entries"></p>

Choose **CIDR**, enter destination `0.0.0.0/0`, select **All Protocols** and leave **Stateless** unchecked. Save the rule and verify the destination and protocol.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network26.webp" width="900" alt="Stateful egress to all IPv4 destinations"></p>

This example allows outbound traffic to any IPv4 destination. Limit destinations and protocols to workload requirements in production. The route table determines where that traffic goes.

## 5. Create the internet gateway

**Step 5.1 — Open Gateways.** Return to `hub_vcn`, select **Gateways** and scroll to **Internet Gateways**. Choose **Create Internet Gateway**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network36.webp" width="900" alt="Create Internet Gateway under the Gateways tab"></p>

**Step 5.2 — Create the gateway.** Enter `IGW` as the name, select `networkcompartment` and retain the advanced defaults. Select **Create Internet Gateway**. Confirm that the gateway is available and enabled before using it as a route target.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network37.webp" width="900" alt="Internet gateway name and compartment"></p>

## 6. Create and associate the public route table manually

**Step 6.1 — Review the existing table.** Under **hub_vcn → Routing**, locate **Default Route Table for hub_vcn**. The zero rule count refers to explicit rules. OCI provides local routing within the VCN by default.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network27.webp" width="900" alt="Default route table with zero explicit rules"></p>

Select **Create Route Table**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network28.webp" width="900" alt="Create Route Table under Routing"></p>

**Step 6.2 — Create the public table.** Enter `Custom_rt_public-subnet` in `networkcompartment`. Leave **Route Rules** empty and select **Create**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network29.webp" width="900" alt="Create Route Table form for Custom_rt_public-subnet"></p>

Confirm the new table is **Available** with zero rules. The next step associates the table with its subnet.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network30.webp" width="900" alt="New public route table alongside the default table"></p>

**Step 6.3 — Edit the public subnet.** Return to **Subnets** and choose `publicsubnet_hub_vcn`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network31.webp" width="900" alt="Select the public subnet for routing"></p>

Confirm the CIDR is `10.0.0.0/24` and open **Actions**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network32.webp" width="900" alt="Actions menu on the public subnet details page"></p>

Choose **Edit**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network33.webp" width="900" alt="Edit option on the public subnet"></p>

**Step 6.4 — Assign the custom table.** Under **Route Table**, choose `Custom_rt_public-subnet`. Keep the subnet mask and DHCP settings unchanged, then select **Save changes**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network34.webp" width="900" alt="Custom_rt_public-subnet in the route table menu"></p>

On **Details**, confirm that **Route Table** links to `Custom_rt_public-subnet`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network35.webp" width="900" alt="Public subnet route table association"></p>

## 7. Add the public subnet route rule

**Step 7.1 — Open the associated table.** Follow the route table link on the public subnet. Select **Route Rules → Add Route Rules**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network38.webp" width="900" alt="Add Route Rules in Custom_rt_public-subnet"></p>

**Step 7.2 — Choose the target type.** Select **Internet Gateway**. The warning about a private IP target applies to a different target type.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network39.webp" width="900" alt="Internet Gateway in the target type menu"></p>

**Step 7.3 — Set the destination and target.** Enter `0.0.0.0/0` for **Destination CIDR Block**, select `networkcompartment` and choose `IGW` as the target. Select **Add Route Rules**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network40.webp" width="900" alt="Default IPv4 route through IGW"></p>

**Step 7.4 — Verify the saved route.** Check that the destination is `0.0.0.0/0`, the target type is **Internet Gateway**, the target is `IGW` and the route type is **Static**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network41.webp" width="900" alt="Saved static route from the public table to IGW"></p>

> **Why does `0.0.0.0/0` appear twice?** In the egress rule, it allows traffic to any IPv4 destination. In the route table, it sends traffic to the gateway when no more specific route matches. Neither setting grants inbound SSH access.

## 8. Create and associate the private route table

**Step 8.1 — Create a separate table.** Open **hub_vcn → Routing → Create Route Table**. Enter `custom_rt_private-subnet` in `networkcompartment`. Leave **Route Rules** empty and select **Create**. Check that the private table has zero explicit rules and the public table has one.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network48.webp" width="900" alt="Private, public and default route tables with their rule counts"></p>

**Step 8.2 — Edit the private subnet.** Open **hub_vcn → Subnets → privatesubnet_hub_vcn**. Confirm the CIDR is `10.0.1.0/24`, then select **Actions → Edit**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network49.webp" width="900" alt="Edit the private subnet from the Actions menu"></p>

**Step 8.3 — Assign and verify the private table.** Choose `custom_rt_private-subnet` in the **Route Table** field and select **Save changes**. On **Details**, verify both **Private Subnet** and the assigned route table.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Network50.webp" width="900" alt="Private subnet details confirming custom_rt_private-subnet"></p>

**Final configuration**

| Subnet | Custom security list | Associated route table | Explicit route |
|---|---|---|---|
| Public | `custom_sl` | `Custom_rt_public-subnet` | `0.0.0.0/0` → `IGW` |
| Private | `custom_sl_private-subnet` | `custom_rt_private-subnet` | None |

Both subnets retain the VCN’s default security list. The private subnet has no direct internet route. Resources in the two subnets can use private IP addresses to communicate through local VCN routing when security rules and host firewalls permit it.


