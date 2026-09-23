# Create a Virtual Cloud Network (VCN) Using the OCI Wizard

> **Objective:** Build and validate an internet-enabled OCI Virtual Cloud Network in a dedicated compartment, then apply compartment-scoped IAM access.  
> **Skills demonstrated:** OCI Networking, CIDR planning, compartment design, routing, gateways, validation and IAM policy configuration.

---

## Lab Outcome

This lab creates:

- A child compartment named **Network**
- One Virtual Cloud Network (VCN)
- One regional public subnet
- One regional private subnet
- Internet, NAT and service gateways
- Route tables, security lists and DHCP options
- An IAM policy for delegated network administration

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

### Connectivity summary

| Component | Purpose |
| --- | --- |
| Public subnet | Supports resources that may require public IP addresses and direct internet access. |
| Private subnet | Prevents resources from receiving public IP addresses. |
| Internet gateway | Provides internet connectivity for appropriately configured public resources. |
| NAT gateway | Allows private resources to initiate outbound internet connections. |
| Service gateway | Provides private access to supported services in the Oracle Services Network. |

> A public subnet alone does not make an instance publicly accessible. The instance also requires a public IP address, an internet-gateway route and appropriate security rules.

---

## Prerequisites

- Access to the OCI Console and the intended region
- Permission to create compartments, VCNs and IAM policies
- An existing OCI group for network administrators
- A non-overlapping private IPv4 CIDR plan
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

**Result:** Networking resources can now be isolated and governed within a dedicated compartment.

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

Complete the **Basic Information** section using the approved naming and addressing plan.

| Field | Professional guidance |
| --- | --- |
| VCN name | Use a consistent name such as `<environment>-vcn`. |
| Compartment | Select **Network**. |
| VCN IPv4 CIDR | Use an RFC 1918 private range that does not overlap existing networks. |
| Public subnet CIDR | Use a unique range contained within the VCN CIDR. |
| Private subnet CIDR | Use a different, non-overlapping range within the VCN CIDR. |
| DNS/IPv6 | Enable only when required by the design. |

![Entering the VCN name and compartment](https://github.com/user-attachments/assets/0f71868e-2cd9-478c-98d8-9931dc58209b)

*Figure 9 — Enter the VCN name and select the Network compartment.*

![Configuring the VCN IPv4 CIDR](https://github.com/user-attachments/assets/02d4b656-0445-4dcf-a0a1-8e9e89395508)

*Figure 10 — Define the VCN address space.*

![Configuring the public subnet](https://github.com/user-attachments/assets/deec7508-a5ac-4023-bdad-89712192dd3f)

*Figure 11 — Configure the regional public subnet.*

![Configuring the private subnet](https://github.com/user-attachments/assets/07b24bbe-f003-420b-9881-23e0f4413af3)

*Figure 12 — Configure the regional private subnet.*

> **CIDR rule:** Both subnet ranges must be contained within the VCN range and must not overlap each other.

Select **Next** after validating the values.

---

## 5. Review and Create

Confirm the following before deployment:

- Correct region and Network compartment
- Correct VCN and subnet names
- Valid, non-overlapping CIDR blocks
- Public and private subnet configuration
- Expected gateways, route tables and security resources

Select **Create** when the configuration is correct.

![Reviewing the VCN configuration](https://github.com/user-attachments/assets/1127a34d-04eb-43e1-a946-c4cef7b4895e)

*Figure 13 — Review the design before provisioning.*

Wait until every workflow item reports successful completion.

---

## 6. Verify the VCN

### 6.1 Open and inspect the VCN

Select **View VCN**, then verify the name, compartment, lifecycle state, DNS information and CIDR block.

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
| Public subnet | Regional; routed to the internet gateway |
| Private subnet | Regional; routed to the NAT and service gateways |
| Internet gateway | Enabled |
| NAT gateway | Available |
| Service gateway | Available |
| Route tables | Contain the intended gateway routes |
| Security lists | Contain only required ingress and egress rules |

---

## 7. Create the Network IAM Policy

Create or verify this policy before a delegated administrator manages the VCN.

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
| `group` | Identifies who receives access. |
| `manage` | Permits lifecycle management of the covered resources. |
| `virtual-network-family` | Covers the VCN and associated networking components. |
| `compartment Network` | Limits the permission to the Network compartment. |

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

> **Least privilege:** Grant `manage virtual-network-family` only to trusted network administrators. Use narrower permissions for users who only need to consume the network.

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
| Authorization error | Verify group membership, policy syntax, attachment level and selected compartment. |
| CIDR validation error | Ensure both subnets are inside the VCN CIDR and do not overlap. |
| Wizard resource failure | Review service limits, quotas and existing unused resources. |
| VCN not visible | Select the region and compartment used during creation. |
| Public instance has no internet | Check its public IP, internet-gateway route and security rules. |
| Private instance has no outbound internet | Check the NAT gateway, private route table and egress rules. |

> Restrict SSH access to trusted source addresses or use OCI Bastion; avoid exposing TCP port 22 to `0.0.0.0/0` in production.

---

## Employer-Ready Project Summary

### Portfolio description

Provisioned and validated an OCI Virtual Cloud Network with regional public and private subnets, internet/NAT/service gateway routing, compartment-based resource isolation and IAM authorization.

### Résumé bullet

> Built an OCI VCN using the Internet Connectivity wizard, implementing public/private subnet segmentation, gateway routing, CIDR validation, compartment governance and `virtual-network-family` IAM access.

### Interview explanation

> I created a dedicated Network compartment and deployed an OCI VCN with public and private regional subnets. I verified the automatically generated gateways, route tables and security controls, then applied a compartment-scoped IAM policy so only the designated administrator group could manage networking resources.

---

## References

- [Oracle: Virtual Networking Wizards](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/quickstartnetworking.htm)
- [Oracle: Networking Overview](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)
- [Oracle: Networking Access Control](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/accesscontrol.htm)
- [Oracle: Policy Syntax](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policysyntax.htm)
- [Oracle: Core Services Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm)

---

**Result:** The VCN, its connectivity components and compartment-scoped IAM access were created and validated successfully.

