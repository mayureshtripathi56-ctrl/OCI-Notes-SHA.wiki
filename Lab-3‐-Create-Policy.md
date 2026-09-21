
# **How to Create a Policy in OCI**

a) Click on Burger Menu

<img width="2720" height="1075" alt="image" src="https://github.com/user-attachments/assets/df553028-052c-4e91-8cfc-fcdd96eb29d6" />

b) Click on **Identity & Security**

<img width="2632" height="1271" alt="image" src="https://github.com/user-attachments/assets/8b25a7ba-864f-431d-8cae-2c64b078029b" />

c) Click on **Policies**

<img width="2638" height="1265" alt="image" src="https://github.com/user-attachments/assets/37fc94cb-3b84-4b3a-8cf7-65397798ec32" />

d) Click on **Create Policy**

<img width="2724" height="1167" alt="image" src="https://github.com/user-attachments/assets/8b78ad62-27c8-40e3-962a-9d338ebf73e5" />

e) Fill the details and assign the compartment you want to attach the policy

<img width="1679" height="601" alt="image" src="https://github.com/user-attachments/assets/28ca693b-c9c0-49c9-bbf3-ab329d3288ab" />

f) Click on Show manual editor

<img width="1758" height="566" alt="image" src="https://github.com/user-attachments/assets/f73a7ac0-7ca2-45fa-8682-05d69e3944c8" />

d) Write the policy statement in manual editor and finally click on Create

<img width="2705" height="1397" alt="image" src="https://github.com/user-attachments/assets/2c5dbca3-b0eb-467a-a290-51026ca2715b" />

# Creating an IAM Policy in OCI

## Overview

An **Identity and Access Management (IAM) policy** is a collection of statements that defines **who can access which OCI resources, what actions they can perform, and where the permissions apply**.

In simple terms, a policy answers four questions:

| Question | Policy component | Example |
|---|---|---|
| Who receives access? | Subject | `group Developers` |
| What level of access is granted? | Verb | `manage` |
| Which resources are covered? | Resource type | `instance-family` |
| Where does the permission apply? | Location | `compartment Development` |

> **Example:** `Allow group Developers to manage instance-family in compartment Development`

OCI policies grant permissions; access that has not been granted is implicitly denied. For secure environments, policies should follow the **principle of least privilege**.

---

## Prerequisites

Before creating the policy, ensure that:

- The required **group** already exists.
- The target **compartment** already exists.
- Your account has permission to create and manage policies.
- You know the resource type and minimum permission level required.

> **Security note:** Before publishing screenshots, conceal personal email addresses, OCIDs, tenancy information, or other sensitive data.

---

## Part A — Create the Policy

### Step 1: Open the Navigation Menu

Sign in to the OCI Console and select the **Navigation menu (☰)** in the upper-left corner.

<p align="center">
  <img src="https://github.com/user-attachments/assets/df553028-052c-4e91-8cfc-fcdd96eb29d6" alt="Opening the OCI navigation menu" width="900">
</p>
<p align="center"><em>Figure 1 — OCI Navigation menu</em></p>

---

### Step 2: Select Identity & Security

From the Navigation menu, select **Identity & Security**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8b25a7ba-864f-431d-8cae-2c64b078029b" alt="Selecting Identity and Security in OCI" width="900">
</p>
<p align="center"><em>Figure 2 — Identity & Security section</em></p>

---

### Step 3: Open Policies

Under **Identity**, select **Policies**.

The page displays the policies attached to the compartment currently selected under **List scope**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/37fc94cb-3b84-4b3a-8cf7-65397798ec32" alt="Opening IAM Policies in OCI" width="900">
</p>
<p align="center"><em>Figure 3 — Policies option</em></p>

---

### Step 4: Start Policy Creation

Select **Create Policy**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8b78ad62-27c8-40e3-962a-9d338ebf73e5" alt="Selecting Create Policy in OCI" width="900">
</p>
<p align="center"><em>Figure 4 — Create Policy option</em></p>

---

### Step 5: Enter the Policy Details

Complete the following fields:

- **Name:** Enter a unique and meaningful name. A policy name cannot be changed after creation.
- **Description:** Briefly explain the purpose and access being granted.
- **Compartment:** Select the compartment to which the **policy object will be attached**.

Example:

```text
Name: Development-Compute-Management
Description: Allows the Developers group to manage compute resources in Development.
Compartment: Root Compartment
```

> **Important distinction:** The compartment selected in this form determines where the policy is stored and who can modify or delete it. The `in compartment ...` or `in tenancy` clause inside each policy statement identifies where the granted access applies.

<p align="center">
  <img src="https://github.com/user-attachments/assets/28ca693b-c9c0-49c9-bbf3-ab329d3288ab" alt="Entering the OCI policy name description and attachment compartment" width="900">
</p>
<p align="center"><em>Figure 5 — Policy details and attachment compartment</em></p>

---

### Step 6: Open the Manual Editor

Select **Show manual editor** to write the IAM statements directly.

The Policy Builder can generate common policies, while the manual editor is useful when you already know the required syntax or need more precise control.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f73a7ac0-7ca2-45fa-8682-05d69e3944c8" alt="Opening the manual policy editor in OCI" width="900">
</p>
<p align="center"><em>Figure 6 — Show manual editor</em></p>

---

### Step 7: Enter the Policy Statement and Create the Policy

Enter one policy statement per line. Review the group, verb, resource type, and location, and then select **Create**.

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/2c5dbca3-b0eb-467a-a290-51026ca2715b" alt="Writing an OCI IAM statement in the manual editor and creating the policy" width="900">
</p>
<p align="center"><em>Figure 7 — Manual policy statement and Create action</em></p>

---

## Part B — Policy Statement Syntax

### General Format

```text
Allow <subject> to <verb> <resource-type> in <location> where <conditions>
```

The `where` condition is optional.

### Syntax Breakdown

| Component | Purpose | Example |
|---|---|---|
| `Allow` | Required keyword that grants access | `Allow` |
| Subject | Group, dynamic group, service, or other supported principal receiving access | `group Developers` |
| Verb | Permission level being granted | `manage` |
| Resource type | Individual resource, resource family, or all resources | `instance-family` |
| Location | Compartment or entire tenancy where access applies | `in compartment Development` |
| Condition | Optional restriction based on supported variables | `where request.region = 'BOM'` |

### Easy Memory Formula

```text
Allow WHO to do WHAT on WHICH RESOURCE in WHICH LOCATION
```

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

- **Who?** `Developers`
- **What action?** `manage`
- **Which resources?** `instance-family`
- **Where?** `Development` compartment

---

## OCI Policy Verbs

OCI uses four common policy verbs, arranged from the lowest to the highest level of access:

```text
inspect → read → use → manage
```

| Verb | General meaning | Typical use case |
|---|---|---|
| `inspect` | List resources with limited details | External or basic auditing |
| `read` | Includes `inspect` and allows viewing resource details | Internal auditing and monitoring |
| `use` | Includes `read` and permits working with existing resources; exact permissions depend on the service | Operators who use but should not fully administer resources |
| `manage` | Grants all supported permissions for the specified resource type | Administrators responsible for the resource lifecycle |

> Always choose the lowest verb that satisfies the business requirement.

---

## Policy Examples

### 1. Inspect Compute Instances

```text
Allow group Auditors to inspect instances in compartment Production
```

The **Auditors** group can list compute instances in the **Production** compartment.

### 2. Read Compute Instances

```text
Allow group Auditors to read instances in compartment Production
```

The group can list the instances and view their available details.

### 3. Use Compute Instances

```text
Allow group Operators to use instances in compartment Production
```

The **Operators** group can perform supported operational actions on existing instances, subject to the permissions included by OCI for that resource type.

### 4. Manage Compute Resources

```text
Allow group Developers to manage instance-family in compartment Development
```

The **Developers** group can manage compute-related resources covered by `instance-family` in the **Development** compartment.

### 5. Manage Block Storage

```text
Allow group Developers to manage volume-family in compartment Development
```

The group can manage block volumes and related resources covered by `volume-family` in the compartment.

### 6. Manage Networking Across the Tenancy

```text
Allow group Network-Admins to manage virtual-network-family in tenancy
```

The **Network-Admins** group can manage supported networking resources throughout the tenancy.

### 7. Read Object Storage Resources

```text
Allow group Storage-Auditors to read object-family in compartment Production
```

The **Storage-Auditors** group receives read access to supported Object Storage resources in **Production**.

### 8. Grant Permissions to Multiple Groups

```text
Allow group Developers, DevOps to manage instance-family in compartment Development
```

Both groups receive the same compute-management permissions.

### 9. Refer to a Group in a Secondary Identity Domain

```text
Allow group 'Engineering-Domain'/'Developers' to manage instance-family in compartment Development
```

For a group in the **Default** identity domain, the domain name can be omitted:

```text
Allow group Developers to manage instance-family in compartment Development
```

For clarity—or when a name contains spaces—you can use the fully qualified format:

```text
Allow group 'Default'/'Practice 1' to manage instance-family in compartment Development
```

### 10. Add an Optional Condition

```text
Allow group Network-Admins to manage virtual-network-family in tenancy where request.region = 'BOM'
```

This condition limits the permission to requests made in the Mumbai region. OCI IAM uses the three-letter region key `BOM` for Mumbai in policy conditions.

---

## Policy Attachment and Scope

Policies can be attached to the **root compartment (tenancy)** or to a child compartment.

- A policy attached to the **root compartment** can grant permissions across the tenancy or within selected child compartments.
- A policy attached to a **child compartment** can grant permissions for that compartment and its descendants, subject to the compartment hierarchy.
- Select the attachment location carefully because it affects who can manage the policy and what locations the policy can target.

---

## Verification

After creating the policy:

1. Confirm that it appears under the correct compartment in **List scope**.
2. Open the policy and verify every statement.
3. Sign in as an authorized test user from the target group.
4. Confirm that the required operation succeeds.
5. Confirm that unrelated operations remain restricted.

Policy changes generally take effect quickly, but propagation to other regions can take several minutes.

---

## Common Errors and Troubleshooting

| Problem | What to check |
|---|---|
| Policy syntax or API error | Confirm the order: subject → verb → resource type → location |
| Group is not recognized | Verify the exact group name and identity domain |
| Compartment is not recognized | Verify the exact compartment name, path, or OCID |
| User still receives `NotAuthorizedOrNotFound` | Confirm group membership, policy scope, resource compartment, and regional propagation |
| Policy cannot be created | Confirm that your user has permission to manage policies in the selected attachment compartment |
| Permission is too broad | Replace `manage` or `all-resources` with a lower verb or narrower resource type |
| Statement copied from formatted text fails | Replace smart quotation marks with normal single quotes and recheck spacing |

---

## Best Practices

- Grant permissions to **groups**, not individual users.
- Follow the **principle of least privilege**.
- Prefer precise resource families instead of `all-resources` when possible.
- Use clear policy names and descriptions.
- Use separate statements for separate resource types or compartments.
- Review policies and group membership regularly.
- Test policies with a non-administrator account.
- Never publish tenancy OCIDs, personal information, passwords, API keys, or private keys.

---

## Workflow Summary

```text
OCI Console
   ↓
Navigation Menu
   ↓
Identity & Security
   ↓
Policies
   ↓
Create Policy
   ↓
Enter Name, Description and Attachment Compartment
   ↓
Show Manual Editor
   ↓
Enter Policy Statement
   ↓
Create and Verify
```

## Key Takeaway

> An OCI IAM policy is a set of allow statements that grants a subject a defined level of access to specific resource types within a tenancy or compartment. Effective policy design combines correct syntax, appropriate attachment, and least-privilege access.

## References

- [Oracle Cloud Infrastructure — Policy Syntax](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policysyntax.htm)
- [Oracle Cloud Infrastructure — Managing Policies](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingpolicies.htm)
- [Oracle Cloud Infrastructure — Subjects in IAM Policies](https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/subject.htm)
- [Oracle Cloud Infrastructure — General Policy Variables](https://docs.oracle.com/en-us/iaas/Content/Identity/policyreference/policyreference_topic-General_Variables_for_All_Requests.htm)

---







