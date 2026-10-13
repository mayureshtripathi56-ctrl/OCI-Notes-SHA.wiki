# **OCI IAM — Users & Groups**

**Overview**

**Users and Groups** are key parts of **Identity and Access Management (IAM)** in Oracle Cloud Infrastructure (OCI).

They help control:

> **Who can access OCI and what they are allowed to do.**

```text
User
  ↓
Group
  ↓
IAM Policy
  ↓
Compartment
  ↓
Resource
```

---

**Example — SHA Course Groups**

At **SHA**, users can be placed in different groups according to the course assigned to them.

```text
Amit   → Cloud Group
Rahul  → Database Group
Neha   → Linux Group
Priya  → SQL Group
```

This keeps users organized and allows each group to receive the required permissions through **IAM policies**.

---

**1. What is a User?**

An **OCI User** represents a person who needs access to OCI.

Examples:

- Administrator
- Developer
- Network Engineer
- Database Administrator
- DevOps Engineer
- Auditor

> Creating a user alone does **not** give access to OCI resources. Access depends on the user's **group membership and IAM policies**.

---

**2. What is a Group?**

A **Group** is a collection of users who need similar permissions.

Instead of giving permissions to every user separately, users are added to the appropriate group.

Example:

```text
Developers Group
      │
      ├── Rahul
      ├── Priya
      └── Amit
```

An IAM policy can then provide access to the whole group.

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

---

**3. How Users, Groups and Policies Work Together**

```text
User
  ↓
Group
  ↓
IAM Policy
  ↓
Compartment
  ↓
OCI Resources
```

- **User** identifies the person.
- **Group** brings similar users together.
- **IAM Policy** defines what the group can do.
- **Compartment** identifies where the permission applies.

---

**Users vs Groups**

| User | Group |
| --- | --- |
| Represents an individual | Represents a collection of users |
| Used for sign-in and identity | Used to organize users |
| Can belong to one or more groups | Can contain multiple users |
| Receives access through group policies | Receives permissions through IAM policies |

---

**Why Groups Are Used**

Groups make IAM management easier by helping to:

- Manage permissions centrally
- Avoid assigning permissions user by user
- Separate users according to their roles
- Apply consistent access controls
- Follow the **Principle of Least Privilege**
- Simplify user management

---

## Creating Users and Groups in OCI

This lab demonstrates how to create users and groups in the Default OCI identity domain.

> The screenshots show the Default identity domain. Use the domain appropriate to your environment.

### Create a User

**Step 1: Open the Burger Menu**

Sign in to the OCI Console and click the **Burger Menu (☰)** in the upper-left corner.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-01.png" alt="Step 1: Open the Burger Menu" width="900" />

---

**Step 2: Open Identity & Security**

Select **Identity & Security** from the Burger Menu.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-02.png" alt="Step 2: Open Identity & Security" width="900" />

---

**Step 3: Open Domains**

Under **Identity**, select **Domains**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-03.png" alt="Step 3: Open Domains" width="765" />

---

**Step 4: Select the identity domain**

Select the **Default** identity domain shown in the Domains list.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-04.png" alt="Step 4: Select the identity domain" width="900" />

---

**Step 5: Open User management**

On the domain details page, select **User management**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-05.png" alt="Step 5: Open User management" width="900" />

---

**Step 6: Start creating a user**

In the **Users** section, click **Create**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-06.png" alt="Step 6: Start creating a user" width="900" />

---

**Step 7: Review the user fields**

Complete the **First name**, **Last name**, and **Username / Email** fields as applicable. Fields marked **Required** must be completed.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-07.png" alt="Step 7: Review the user fields" width="900" />

---

**Step 8: Enter the user details**

Enter the user’s details. If **Use the email address as the username** is enabled, supply the intended email address. The values shown are examples from this lab.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-08.png" alt="Step 8: Enter the user details" width="900" />

---

**Step 9: Review group membership**

Review the available groups and select only those required for the user’s responsibilities. Membership in **Administrators** should be limited to users who need administrative access.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-09.png" alt="Step 9: Review group membership" width="900" />

---

**Step 10: Create the user**

Review the details and selected groups, then click **Create**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-10.png" alt="Step 10: Create the user" width="900" />

---

**Step 11: Verify the user**

Confirm that the user details page opens and the user’s status is **Active**. Review the **Groups** tab to verify membership when needed.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-11.png" alt="Step 11: Verify the user" width="886" />

---

### Create a Group

**Step 12: Open group management**

Return to the **Default** domain and select **User management**. Locate the **Groups** section.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-12.png" alt="Step 12: Open group management" width="900" />

---

**Step 13: Start creating a group**

In the **Groups** section, click **Create group**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-13.png" alt="Step 13: Start creating a group" width="657" />

---

**Step 14: Enter the group details**

Enter a clear **Name** and **Description**. This lab uses **Practice1**. For other environments, choose a name that reflects the group’s purpose.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-14.png" alt="Step 14: Enter the group details" width="900" />

---

**Step 15: Select group members**

Under **Users**, select the checkboxes for the users who should belong to the group.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-15.png" alt="Step 15: Select group members" width="900" />

---

**Step 16: Create the group**

Review the group details and selected users, then click **Create**.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-16.png" alt="Step 16: Create the group" width="900" />

---

**Step 17: Verify the group**

Confirm that the **Practice1** group details page opens. Review **Group information** and the **Users** tab to verify the group and its membership.

<img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-users-groups-step-17.png" alt="Step 17: Verify the group" width="900" />

---

**Access to OCI Resources**

Creating a user or group does not itself grant access to OCI resources. Resource access requires an appropriate IAM policy for the group. Apply the minimum permissions needed.

**Workflow Summary**

```text
OCI Console
     ↓
Burger Menu
     ↓
Identity & Security
     ↓
Domains
     ↓
Identity Domain
     ↓
User Management / Users / Groups
     ↓
Create and Assign
     ↓
IAM Policy
     ↓
OCI Resources
```

**Key Takeaway**

> **Users are individual identities, Groups organize users with similar requirements, and IAM Policies control what those groups can access in OCI.**
