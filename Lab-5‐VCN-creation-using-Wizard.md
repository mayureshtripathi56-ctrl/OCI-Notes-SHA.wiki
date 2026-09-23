# Create a Virtual Cloud Network (VCN) Using the OCI Wizard

> **Objective:** Create a private network inside Oracle Cloud, connect it safely to the internet and control who can manage it.  
> **Skills demonstrated:** OCI networking, IP-address planning, public/private subnet design, routing, gateways, verification and access control.

---

## Lab Outcome

Think of a **Virtual Cloud Network (VCN)** as your organisation's private network inside Oracle Cloud. In this lab, the OCI Wizard builds the main networking components for you.

This lab creates:

- A child compartment named **Network**
- One Virtual Cloud Network (VCN)
- One regional public subnet
- One regional private subnet
- Internet, NAT and service gateways
- Route tables, security lists and DHCP options
- An IAM policy for delegated network administration

### Important terms in simple language

| Term | Simple meaning |
| --- | --- |
| Compartment | A folder used to organise OCI resources and control access. |
| VCN | Your private network inside Oracle Cloud. |
| CIDR block | The range of IP addresses available to a network or subnet. |
| Subnet | A smaller section of the VCN used to group similar resources. |
| Public subnet | A subnet for resources that may need direct internet access. |
| Private subnet | A subnet for internal resources that should not receive public IP addresses. |
| Route table | A set of directions that tells network traffic where to go. |
| Security list | Firewall-like rules that allow or block network traffic. |
| Gateway | A controlled doorway between the VCN and another network or OCI service. |
| IAM policy | A permission rule that defines who can do what and where. |

```mermaid
flowchart TD
    VCN["Virtual Cloud Network"]
    PUB["Public subnet"]
    PRI["Private subnet"]
    IGW["Internet gateway"]
    NAT["NAT gateway"]
    SGW["Service gateway"]

    VCN --> PUB
    VCN --> PRI
    PUB --> IGW
    PRI --> NAT
    PRI --> SGW
```

### What each network component does

| Component | Purpose |
| --- | --- |
| Public subnet | A section for resources, such as a public web server, that may need a public IP address. |
| Private subnet | A protected section for internal resources, such as an application or database server. |
| Internet gateway | The doorway used by public resources to communicate with the internet. |
| NAT gateway | Lets private resources download updates without making them directly reachable from the internet. |
| Service gateway | Lets private resources reach supported OCI services without using the public internet. |

> **Remember:** Placing a server in a public subnet does not automatically expose it to the internet. It also needs a public IP address, the correct route and a security rule that allows the required traffic.

---

## Prerequisites

- Access to the OCI Console and the intended region
- Permission to create compartments, VCNs and IAM policies
- An existing OCI group containing the people who will manage the network
- A private IPv4 address range that is not already used by another connected network
- Sufficient tenancy service limits

---

## 1. Create the Network Compartment

1. Open **Identity & Security → Compartments**.
2. Select **Create Compartment**.
3. Enter `Network` as the compartment name and provide a meaningful description.
4. Select the appropriate parent compartment.
5. Select **Create Compartment**.

![Reviewing the parent compartment](https://github.com/user-attachments/assets/2dc40a22-8da5-4c86-974d-564aa699eda9)

*Figure 1 — Identify the correct parent compartment.*

![Network child compartment created](https://github.com/user-attachments/assets/d6ff3c76-4bc9-42a3-aa34-ca22a8e3a1a7)

*Figure 2 — Confirm the Network child compartment.*

**Result:** The network has its own organised location, making it easier to manage permissions and find related resources.

---

## 2. Open the Virtual Cloud Networks Page

1. Open the OCI navigation menu and select **Networking**.
2. Select **Virtual Cloud Networks**.
3. Confirm the correct OCI region and select the **Network** compartment.

![Opening Networking from the OCI menu](https://github.com/user-attachments/assets/29b8171f-900c-4325-91c2-6dfd5e059248)

*Figure 3 — Open the Networking service.*

![Selecting Virtual Cloud Networks](https://github.com/user-attachments/assets/2d321aa1-ce8d-4ced-ae05-02fc0ff01720)

*Figure 4 — Open the Virtual Cloud Networks page.*

---

## 3. Start the VCN Wizard

1. On the Virtual Cloud Networks page, select **Actions**.
2. Select **Start VCN Wizard**.
3. Choose **Create VCN with Internet Connectivity**.
4. Select **Start VCN Wizard**.

![Opening the Actions menu](https://github.com/user-attachments/assets/3995a3d6-ceec-4ec5-916d-adf139541a9f)

*Figure 5 — Open the VCN Actions menu.*

![Selecting Start VCN Wizard](https://github.com/user-attachments/assets/c63c39f1-3625-487b-aace-ac06f6aa0f08)

*Figure 6 — Launch the guided workflow.*

![Selecting Create VCN with Internet Connectivity](https://github.com/user-attachments/assets/0451d012-c12d-4853-9a34-787a3bbc73b2)

*Figure 7 — Select the internet-connectivity architecture.*

![Starting the VCN Wizard](https://github.com/user-attachments/assets/34201970-51ba-44e3-89a4-f504e3d81e4b)

*Figure 8 — Start the selected wizard.*

---

## 4. Configure the VCN and Subnets

Complete the **Basic Information** section. The VCN receives one large IP-address range, and the public and private subnets each receive a smaller part of that range.

| Field | What to enter and why |
| --- | --- |
| VCN name | Use a clear name such as `training-vcn`, `dev-vcn` or `production-vcn`. |
| Compartment | Select **Network**. |
| VCN IPv4 CIDR | Enter the full private IP-address range available to this VCN. It must not clash with another connected network. |
| Public subnet CIDR | Assign a smaller range from inside the VCN range for public-facing resources. |
| Private subnet CIDR | Assign a different range from inside the VCN range for internal resources. |
| DNS/IPv6 | Keep the lab defaults unless your design specifically requires different settings. |

![Entering the VCN name and compartment](https://github.com/user-attachments/assets/0f71868e-2cd9-478c-98d8-9931dc58209b)

*Figure 9 — Enter the VCN name and select the Network compartment.*

![Configuring the VCN IPv4 CIDR](https://github.com/user-attachments/assets/02d4b656-0445-4dcf-a0a1-8e9e89395508)

*Figure 10 — Define the VCN address space.*

![Configuring the public subnet](https://github.com/user-attachments/assets/deec7508-a5ac-4023-bdad-89712192dd3f)

*Figure 11 — Configure the regional public subnet.*

![Configuring the private subnet](https://github.com/user-attachments/assets/07b24bbe-f003-420b-9881-23e0f4413af3)

*Figure 12 — Configure the regional private subnet.*

> **Simple CIDR rule:** The public and private subnet ranges must fit inside the VCN range and must never contain the same IP addresses.

Select **Next** after validating the values.

---

## 5. Review and Create

Before OCI creates anything, check the summary carefully:

- Correct region and Network compartment
- Correct VCN and subnet names
- Valid IP ranges with no overlap
- Public and private subnet configuration
- Expected gateways, route tables and security resources

Select **Create** when the configuration is correct.

![Reviewing the VCN configuration](https://github.com/user-attachments/assets/1127a34d-04eb-43e1-a946-c4cef7b4895e)

*Figure 13 — Review the design before provisioning.*

OCI now creates the VCN and its supporting components. Wait until every item shows **Succeeded** before leaving the page.

---

## 6. Verify the VCN

### 6.1 Open and inspect the VCN

Select **View VCN**. Confirm that the name, compartment and IP range are correct and that the lifecycle state is **Available**, which means the network is ready to use.

![Selecting View VCN](https://github.com/user-attachments/assets/11a51e54-ee6b-4b82-8ec6-65d83a5e1dda)

*Figure 14 — Open the completed VCN.*

![Reviewing the VCN details](https://github.com/user-attachments/assets/9fffe962-81c7-432b-9856-3686d9a44f11)

*Figure 15 — Review the VCN and associated resources.*

### 6.2 Verify it from the compartment view

Return to the Virtual Cloud Networks list, select the **Network** compartment and confirm that the VCN state is **Available**.

![Verifying the VCN in the Network compartment](https://github.com/user-attachments/assets/47f648c6-099c-497e-a4bb-b345d1aed04c)

*Figure 16 — Confirm the VCN in the selected compartment.*

### 6.3 Validate the generated resources

| Resource | Expected state or configuration |
| --- | --- |
| Public subnet | Created across the region and connected to the internet gateway |
| Private subnet | Created across the region and connected to the NAT and service gateways |
| Internet gateway | Enabled |
| NAT gateway | Available |
| Service gateway | Available |
| Route tables | Contain the intended gateway routes |
| Security lists | Contain only required ingress and egress rules |

---

## 7. Create the Network IAM Policy

An **IAM policy** is a permission statement. It tells OCI which group can perform an action and where that action is allowed. Create or verify the following policy before a delegated administrator manages the VCN.

### Standard policy statement

```text
Allow group <group-name> to manage virtual-network-family in compartment Network
```

For a nested compartment, use the compartment path:

```text
Allow group <group-name> to manage virtual-network-family in compartment <parent-compartment>:Network
```

For an identity-domain-qualified group, use the exact identifier supplied by OCI Policy Builder:

```text
Allow group '<identity-domain>'/'<group-name>' to manage virtual-network-family in compartment Network
```

### Policy meaning

| Element | Meaning |
| --- | --- |
| `group` | The team that receives the permission. |
| `manage` | Allows the group to create, update and delete the covered network resources. |
| `virtual-network-family` | Includes the VCN, subnets, gateways, route tables and other related network resources. |
| `compartment Network` | Keeps the permission limited to the Network compartment. |

### Procedure

1. Open **Identity & Security → Policies**.
2. Select the tenancy or parent compartment that governs the target compartment.
3. Select **Create Policy**.
4. Enter a clear name and business description.
5. Add the applicable statement and select **Create**.

![Creating the network IAM policy](https://github.com/user-attachments/assets/bb087e16-bbf7-4ab9-b76c-555dfc54ec9b)

*Figure 17 — Create the compartment-scoped policy.*

![Reviewing the completed policy](https://github.com/user-attachments/assets/44747cf1-ef79-4a76-95d7-fc79caf92653)

*Figure 18 — Confirm the group, verb, resource family and compartment.*

> **Security note:** This is a powerful permission. Give it only to trusted network administrators. Other users should receive only the minimum access needed for their work.

---

## Completion Checklist

- [ ] Network child compartment created under the correct parent
- [ ] VCN created in the correct region and compartment
- [ ] Public and private subnet CIDRs are valid and non-overlapping
- [ ] Internet, NAT and service gateways are available
- [ ] Public and private route tables contain the correct routes
- [ ] Security rules have been reviewed for unnecessary exposure
- [ ] IAM policy references the correct group and compartment
- [ ] A permitted group member can access the network as intended

---

## Common Issues

| Issue | Resolution |
| --- | --- |
| Authorization error | Check that the user belongs to the correct group and that the policy points to the correct compartment. |
| CIDR validation error | Check that both subnet ranges fit inside the VCN range and do not share addresses. |
| Wizard resource failure | Check whether the tenancy has reached a service limit or quota. |
| VCN not visible | Select the region and compartment used during creation. |
| Public server has no internet | Check its public IP address, internet-gateway route and security rules. |
| Private server cannot download updates | Check the NAT gateway, private route table and outgoing security rules. |

> Restrict SSH access to trusted source addresses or use OCI Bastion; avoid exposing TCP port 22 to `0.0.0.0/0` in production.

---


## References

- [Oracle: Virtual Networking Wizards](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/quickstartnetworking.htm)
- [Oracle: Networking Overview](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)
- [Oracle: Networking Access Control](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/accesscontrol.htm)
- [Oracle: Policy Syntax](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policysyntax.htm)
- [Oracle: Core Services Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm)

---

**Result:** The VCN, its connectivity components and compartment-scoped IAM access were created and validated successfully.
