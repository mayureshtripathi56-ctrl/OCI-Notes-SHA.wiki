# **Create A VCN using Wizard**

## 1. Create a Network compartment as child compartment under Parent compartment as shown below

<img width="2718" height="1060" alt="image" src="https://github.com/user-attachments/assets/2dc40a22-8da5-4c86-974d-564aa699eda9" />
<img width="2682" height="908" alt="image" src="https://github.com/user-attachments/assets/d6ff3c76-4bc9-42a3-aa34-ca22a8e3a1a7" />

## 2. Go to burger menu and click on **Networking **

<img width="2730" height="1308" alt="image" src="https://github.com/user-attachments/assets/29b8171f-900c-4325-91c2-6dfd5e059248" />

## 3. Next Click on **Virtual Cloud Networks**

<img width="2730" height="1308" alt="image" src="https://github.com/user-attachments/assets/2d321aa1-ce8d-4ced-ae05-02fc0ff01720" />

## 4. Go to **Actions**

<img width="2725" height="809" alt="image" src="https://github.com/user-attachments/assets/3995a3d6-ceec-4ec5-916d-adf139541a9f" />

## 5. Click on **Start VCN Wizard**

<img width="2714" height="799" alt="image" src="https://github.com/user-attachments/assets/c63c39f1-3625-487b-aace-ac06f6aa0f08" />

## 6. Select **Create VCN With Internet Connectivity**

<img width="2106" height="1374" alt="image" src="https://github.com/user-attachments/assets/0451d012-c12d-4853-9a34-787a3bbc73b2" />

## 7. Now click on **Start VCN Wizard**

<img width="2106" height="1374" alt="image" src="https://github.com/user-attachments/assets/34201970-51ba-44e3-89a4-f504e3d81e4b" />

## 8. Now follow the steps and fill the **basic information** and click on **Next**

<img width="2711" height="1323" alt="image" src="https://github.com/user-attachments/assets/0f71868e-2cd9-478c-98d8-9931dc58209b" />
<img width="2699" height="1081" alt="image" src="https://github.com/user-attachments/assets/02d4b656-0445-4dcf-a0a1-8e9e89395508" />
<img width="2715" height="1062" alt="image" src="https://github.com/user-attachments/assets/deec7508-a5ac-4023-bdad-89712192dd3f" />
<img width="2639" height="1231" alt="image" src="https://github.com/user-attachments/assets/07b24bbe-f003-420b-9881-23e0f4413af3" />

## 9. Review the details & Click on **Create**

<img width="2700" height="1034" alt="image" src="https://github.com/user-attachments/assets/1127a34d-04eb-43e1-a946-c4cef7b4895e" />

## 10. Click on **View VCN**

<img width="2705" height="1354" alt="image" src="https://github.com/user-attachments/assets/11a51e54-ee6b-4b82-8ec6-65d83a5e1dda" />

## 11. Below are the details of the VCN created

<img width="2681" height="1300" alt="image" src="https://github.com/user-attachments/assets/9fffe962-81c7-432b-9856-3686d9a44f11" />

## Now to verify that service is created Go back one step and select the respective compartment

<img width="2720" height="1068" alt="image" src="https://github.com/user-attachments/assets/47f648c6-099c-497e-a4bb-b345d1aed04c" />

# Create a Policy for this service on Network compartment

<img width="2715" height="1518" alt="image" src="https://github.com/user-attachments/assets/bb087e16-bbf7-4ab9-b76c-555dfc54ec9b" />

## Finally Created Policy Details

<img width="2620" height="953" alt="image" src="https://github.com/user-attachments/assets/44747cf1-ef79-4a76-95d7-fc79caf92653" />


# OCI Lab: Create a Virtual Cloud Network Using the VCN Wizard

> **Lab focus:** OCI Networking, compartment design, CIDR planning, internet connectivity and IAM access control  
> **Difficulty:** Beginner  
> **Console:** Oracle Cloud Infrastructure (OCI)  
> **Last reviewed:** 23 September 2026

---

## Table of Contents

1. [Lab Overview](#lab-overview)
2. [Learning Objectives](#learning-objectives)
3. [Prerequisites](#prerequisites)
4. [Target Architecture](#target-architecture)
5. [Create the Network Compartment](#1-create-the-network-compartment)
6. [Open the Virtual Cloud Networks Page](#2-open-the-virtual-cloud-networks-page)
7. [Start the VCN Wizard](#3-start-the-vcn-wizard)
8. [Configure the VCN](#4-configure-the-vcn)
9. [Review and Create](#5-review-and-create-the-network)
10. [Verify the VCN](#6-verify-the-vcn-and-network-resources)
11. [Create the IAM Policy](#7-create-an-iam-policy-for-network-administration)
12. [Validation Checklist](#validation-checklist)
13. [Troubleshooting](#troubleshooting)
14. [Professional Summary](#professional-summary)
15. [References](#references)

---

## Lab Overview

In this lab, a dedicated child compartment named **Network** is created beneath a parent compartment. The OCI **Create VCN with Internet Connectivity** wizard is then used to provision a functional network containing public and private subnets, gateways, routing and baseline security rules.

An IAM policy is also created to provide a designated administrator group with permission to manage networking resources in the Network compartment.

### Skills demonstrated

- Designing an OCI compartment hierarchy for resource isolation
- Creating a Virtual Cloud Network (VCN)
- Planning non-overlapping VCN and subnet CIDR blocks
- Distinguishing public and private subnet connectivity
- Understanding internet, NAT and service gateways
- Validating automatically created route tables and security lists
- Applying compartment-scoped IAM authorization
- Documenting cloud implementation work professionally

---

## Learning Objectives

After completing this lab, you should be able to:

1. Create a child compartment for networking resources.
2. Navigate to the OCI Virtual Cloud Networks service.
3. Use the VCN Wizard to create an internet-connected network.
4. Identify the resources automatically provisioned by the wizard.
5. Verify the VCN and its associated networking components.
6. Write an IAM policy using the `virtual-network-family` resource type.

---

## Prerequisites

Before starting, confirm that:

- You can sign in to the OCI Console.
- You are working in the intended OCI region.
- You have permission to create compartments, VCNs and IAM policies.
- Your proposed VCN and subnet CIDR blocks do not overlap with existing networks.
- The tenancy has sufficient service limits for the required network resources.
- An OCI group exists for the users who will administer the network.

> **Production recommendation:** Apply the IAM policy before asking a delegated network administrator to create the VCN. A tenancy administrator may complete the lab first and add the policy afterward for demonstration purposes.

---

## Target Architecture

The wizard creates the following logical design:

```mermaid
flowchart TD
    VCN["Virtual Cloud Network"]
    PUB["Regional public subnet"]
    PRI["Regional private subnet"]
    IGW["Internet gateway"]
    NAT["NAT gateway"]
    SGW["Service gateway"]

    VCN --> PUB
    VCN --> PRI
    PUB --> IGW
    PRI --> NAT
    PRI --> SGW
```

### Resources created by the wizard

| Resource | Purpose |
| --- | --- |
| VCN | Provides a logically isolated, software-defined network within one OCI region. |
| Public subnet | Hosts resources that may require public IP addresses and direct internet connectivity. |
| Private subnet | Hosts resources that must not receive public IP addresses. |
| Internet gateway | Enables internet connectivity for appropriately configured resources in the public subnet. |
| NAT gateway | Enables private resources to initiate outbound internet connections without accepting unsolicited inbound internet connections. |
| Service gateway | Provides private connectivity to supported services in the Oracle Services Network. |
| Route tables | Direct traffic from each subnet to the appropriate gateway. |
| Security lists | Provide baseline stateful ingress and egress rules for subnet traffic. |
| DHCP options | Supply network configuration such as DNS behavior to resources in the VCN. |

> **Important:** A public subnet does not automatically make every instance publicly reachable. The instance also needs a public IP address, an appropriate route and permitted traffic in its security list or network security group.

---

## 1. Create the Network Compartment

A dedicated compartment improves governance by separating networking resources from compute, database and application resources.

1. Open the OCI navigation menu.
2. Go to **Identity & Security → Compartments**.
3. Select **Create Compartment**.
4. Enter a meaningful name, such as `Network`.
5. Add a clear description, for example: `Compartment for OCI networking resources`.
6. Select the appropriate **Parent Compartment**.
7. Select **Create Compartment**.

![OCI compartment hierarchy before creating the Network child compartment](https://github.com/user-attachments/assets/2dc40a22-8da5-4c86-974d-564aa699eda9)

*Figure 1 — Reviewing the parent compartment under which the Network compartment will be created.*

![OCI Network child compartment created beneath the parent compartment](https://github.com/user-attachments/assets/d6ff3c76-4bc9-42a3-aa34-ca22a8e3a1a7)

*Figure 2 — Confirming the new Network compartment in the compartment hierarchy.*

### Expected result

The **Network** compartment is visible as a child of the selected parent compartment and is available for resource placement and policy scoping.

---

## 2. Open the Virtual Cloud Networks Page

### 2.1 Open Networking

From the OCI Console, open the navigation menu and select **Networking**.

![Opening Networking from the OCI navigation menu](https://github.com/user-attachments/assets/29b8171f-900c-4325-91c2-6dfd5e059248)

*Figure 3 — Accessing OCI Networking from the main navigation menu.*

### 2.2 Select Virtual Cloud Networks

Under Networking, select **Virtual Cloud Networks**.

![Selecting Virtual Cloud Networks in OCI](https://github.com/user-attachments/assets/2d321aa1-ce8d-4ced-ae05-02fc0ff01720)

*Figure 4 — Opening the Virtual Cloud Networks service page.*

> **Check before continuing:** Select the intended region and the **Network** compartment. OCI VCNs are regional resources.

---

## 3. Start the VCN Wizard

### 3.1 Open the Actions menu

On the Virtual Cloud Networks page, select **Actions**.

![Opening the Actions menu on the Virtual Cloud Networks page](https://github.com/user-attachments/assets/3995a3d6-ceec-4ec5-916d-adf139541a9f)

*Figure 5 — Opening the VCN Actions menu.*

### 3.2 Select Start VCN Wizard

Select **Start VCN Wizard**.

![Selecting Start VCN Wizard](https://github.com/user-attachments/assets/c63c39f1-3625-487b-aace-ac06f6aa0f08)

*Figure 6 — Launching the guided VCN creation workflow.*

### 3.3 Choose the connectivity template

Select **Create VCN with Internet Connectivity**.

![Selecting Create VCN with Internet Connectivity](https://github.com/user-attachments/assets/0451d012-c12d-4853-9a34-787a3bbc73b2)

*Figure 7 — Choosing the Internet Connectivity architecture.*

### 3.4 Launch the selected wizard

Select **Start VCN Wizard** to open the configuration form.

![Starting the selected VCN wizard](https://github.com/user-attachments/assets/34201970-51ba-44e3-89a4-f504e3d81e4b)

*Figure 8 — Starting the VCN with Internet Connectivity wizard.*

---

## 4. Configure the VCN

Complete the **Basic Information** section using your approved naming and IP-addressing plan.

### Recommended input checklist

| Field | Guidance |
| --- | --- |
| VCN name | Use a descriptive and consistent name, such as `training-vcn` or `<environment>-vcn`. |
| Compartment | Select the **Network** compartment created earlier. |
| VCN IPv4 CIDR block | Use an RFC 1918 private range that does not overlap with existing or planned networks. |
| Public subnet CIDR | Must be contained within the VCN CIDR and must not overlap the private subnet. |
| Private subnet CIDR | Must be contained within the VCN CIDR and must not overlap the public subnet. |
| DNS | Enable DNS resolution when hostnames will be used inside the VCN. |
| IPv6 | Enable only when it is part of the approved network design. |

> **CIDR validation rule:** Each subnet CIDR must be a unique, non-overlapping subset of the VCN CIDR block.

![Entering the VCN name and selecting the Network compartment](https://github.com/user-attachments/assets/0f71868e-2cd9-478c-98d8-9931dc58209b)

*Figure 9 — Entering the VCN name and resource compartment.*

![Configuring the VCN IPv4 CIDR block](https://github.com/user-attachments/assets/02d4b656-0445-4dcf-a0a1-8e9e89395508)

*Figure 10 — Configuring the VCN address space.*

![Configuring the public subnet CIDR block](https://github.com/user-attachments/assets/deec7508-a5ac-4023-bdad-89712192dd3f)

*Figure 11 — Configuring the regional public subnet.*

![Configuring the private subnet and completing the basic information](https://github.com/user-attachments/assets/07b24bbe-f003-420b-9881-23e0f4413af3)

*Figure 12 — Configuring the regional private subnet and completing the wizard inputs.*

After confirming the values, select **Next**.

---

## 5. Review and Create the Network

Review the proposed resources before deployment.

Confirm that:

- The VCN is being created in the correct compartment and region.
- The VCN CIDR block matches the approved address plan.
- The public and private subnet CIDRs are contained within the VCN range.
- The subnet CIDRs do not overlap.
- The displayed gateways, route tables and security lists match the intended design.

When the configuration is correct, select **Create**.

![Reviewing the VCN configuration before creation](https://github.com/user-attachments/assets/1127a34d-04eb-43e1-a946-c4cef7b4895e)

*Figure 13 — Reviewing all VCN and subnet settings before deployment.*

> **Operational note:** Wait until every workflow item shows a successful status. Do not close the workflow while resources are still being provisioned.

---

## 6. Verify the VCN and Network Resources

### 6.1 Open the VCN

After the workflow completes successfully, select **View VCN**.

![Selecting View VCN after successful provisioning](https://github.com/user-attachments/assets/11a51e54-ee6b-4b82-8ec6-65d83a5e1dda)

*Figure 14 — Opening the newly created VCN.*

### 6.2 Review the VCN details

Verify the VCN name, lifecycle state, compartment, DNS information and CIDR block.

![Reviewing the newly created VCN details](https://github.com/user-attachments/assets/9fffe962-81c7-432b-9856-3686d9a44f11)

*Figure 15 — Reviewing the VCN configuration and associated resources.*

### 6.3 Verify the VCN from the compartment view

Return to the Virtual Cloud Networks list, select the **Network** compartment and confirm that the VCN appears with an **Available** lifecycle state.

![Verifying the VCN in the Network compartment](https://github.com/user-attachments/assets/47f648c6-099c-497e-a4bb-b345d1aed04c)

*Figure 16 — Confirming the VCN in the selected compartment.*

### Verify the automatically created components

Open the VCN and verify the following resources:

| Component | Expected validation |
| --- | --- |
| Public subnet | Regional subnet with routing to the internet gateway |
| Private subnet | Regional subnet with routing to the NAT and service gateways |
| Internet gateway | Created and enabled |
| NAT gateway | Created and available |
| Service gateway | Created and associated with Oracle Services Network access |
| Public route table | Contains an internet-gateway route for the intended destination |
| Private route table | Contains appropriate routes to the NAT and service gateways |
| Security lists | Contain only the ingress and egress rules required by the design |

---

## 7. Create an IAM Policy for Network Administration

OCI IAM policies define **who** can perform **which actions** on **which resources** and **where** those permissions apply.

### 7.1 Policy statement

For a group that requires full management access to networking resources in the Network compartment, use:

```text
Allow group <group-name> to manage virtual-network-family in compartment Network
```

If the Network compartment is nested and the policy is attached above the parent compartment, specify the compartment path:

```text
Allow group <group-name> to manage virtual-network-family in compartment <parent-compartment>:Network
```

For an identity-domain-qualified group, use the exact group identifier presented by the OCI Policy Builder, for example:

```text
Allow group '<identity-domain>'/'<group-name>' to manage virtual-network-family in compartment Network
```

### 7.2 What the statement means

| Policy element | Meaning |
| --- | --- |
| `Allow` | Grants the specified permission. |
| `group <group-name>` | Identifies the OCI group receiving access. |
| `manage` | Grants the highest standard verb level: inspect, read, use, create, update and delete, subject to the service's permission mapping. |
| `virtual-network-family` | Covers the VCN and related networking resource types, including subnets, gateways, route tables and security lists. |
| `in compartment Network` | Restricts the authorization to the Network compartment. |

### 7.3 Create the policy

1. Open **Identity & Security → Policies**.
2. Select the tenancy or parent compartment that can govern the target **Network** compartment.
3. Select **Create Policy**.
4. Enter a professional policy name, such as `Network-Administrators-Policy`.
5. Add a clear description of the business purpose.
6. Select **Manual Editor** if required.
7. Enter the appropriate policy statement.
8. Review the scope carefully and select **Create**.

![Creating an IAM policy for the Network compartment](https://github.com/user-attachments/assets/bb087e16-bbf7-4ab9-b76c-555dfc54ec9b)

*Figure 17 — Creating the compartment-scoped network administration policy.*

### 7.4 Verify the policy

Confirm that the policy is active and that the statement references the correct group, resource family and compartment.

![Reviewing the final OCI network policy](https://github.com/user-attachments/assets/44747cf1-ef79-4a76-95d7-fc79caf92653)

*Figure 18 — Final policy details and authorization statement.*

> **Least-privilege recommendation:** Use `manage virtual-network-family` only for trusted network administrators. Users who only need to launch instances may require narrower permissions instead of full network-management access.

---

## Validation Checklist

Use this checklist before marking the lab complete:

- [ ] The Network compartment exists beneath the intended parent compartment.
- [ ] The correct OCI region is selected.
- [ ] The VCN is stored in the Network compartment.
- [ ] The VCN lifecycle state is **Available**.
- [ ] The VCN CIDR matches the approved IP-addressing plan.
- [ ] The public and private subnet CIDRs are valid and non-overlapping.
- [ ] A regional public subnet exists.
- [ ] A regional private subnet exists.
- [ ] The internet gateway is enabled.
- [ ] The NAT gateway is available.
- [ ] The service gateway is available.
- [ ] Public and private route tables contain the intended routes.
- [ ] Security-list rules have been reviewed and unnecessary exposure removed.
- [ ] The IAM policy references the correct group and compartment.
- [ ] A permitted group member can view or manage the network as intended.

---

## Troubleshooting

| Issue | Likely cause | Recommended action |
| --- | --- | --- |
| `NotAuthorizedOrNotFound` or authorization failure | The user or group does not have the required permission, or the wrong compartment is selected. | Verify group membership, policy syntax, policy attachment level and compartment selection. Allow time for IAM changes to propagate. |
| CIDR validation error | A subnet is outside the VCN CIDR or overlaps another subnet. | Recalculate the address plan and use unique subnet ranges contained within the VCN range. |
| Wizard cannot create a resource | A service limit or quota might have been reached. | Review tenancy limits, quotas and existing unused resources. |
| VCN is not visible | The console is showing a different region or compartment. | Select the region and Network compartment used during creation. |
| Public instance cannot reach the internet | Missing public IP, route, gateway state or security rule. | Verify the instance public IP, subnet route table, internet gateway and NSG/security-list rules. |
| Private instance cannot download updates | Missing NAT route or blocked egress. | Verify the private route table, NAT gateway and egress security rules. |
| SSH is exposed broadly | A rule allows TCP port 22 from `0.0.0.0/0`. | Restrict the source CIDR to a trusted administrative IP range or use OCI Bastion. |

---

## Security and Operational Best Practices

- Use a documented, non-overlapping IP-addressing plan before creating the VCN.
- Keep application workloads in private subnets unless public exposure is required.
- Prefer Network Security Groups for workload-specific traffic controls.
- Restrict administrative ports such as SSH to trusted sources.
- Apply least-privilege IAM policies at the lowest practical compartment scope.
- Use consistent resource names, descriptions and defined tags.
- Review route tables and security rules after wizard-based provisioning.
- Enable logging and monitoring appropriate to the environment.
- Record the region, compartment, CIDRs, gateway configuration and policy owner in the implementation documentation.

---

## Professional Summary

### Implementation summary

This lab provisioned a compartment-isolated OCI network using the VCN Wizard. The implementation included regional public and private subnets, internet, NAT and service gateways, route tables, security controls and a compartment-scoped IAM policy for network administration.

### Résumé-ready project statement

> Provisioned and validated an Oracle Cloud Infrastructure Virtual Cloud Network using the VCN Wizard, implementing public and private subnet segmentation, internet/NAT/service gateway routing, compartment-based governance and IAM authorization through the `virtual-network-family` resource type.

### Interview explanation

> I created a dedicated Network compartment and used OCI's Internet Connectivity wizard to deploy a VCN with regional public and private subnets. I verified the gateway and route-table behavior for each subnet and applied a compartment-scoped IAM policy so that only the designated administrator group could manage networking resources. I also reviewed CIDR boundaries and security rules to avoid overlapping networks and unnecessary exposure.

---

## References

- [Oracle — Virtual Networking Wizards](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/quickstartnetworking.htm)
- [Oracle — Networking Overview](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)
- [Oracle — Creating a VCN](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/create_vcn.htm)
- [Oracle — Networking Access Control](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/accesscontrol.htm)
- [Oracle — Policy Syntax](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policysyntax.htm)
- [Oracle — Core Services Policy Reference](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/corepolicyreference.htm)

---

## Completion Status

**Result:** VCN created, network components verified and compartment-scoped IAM policy documented successfully.





