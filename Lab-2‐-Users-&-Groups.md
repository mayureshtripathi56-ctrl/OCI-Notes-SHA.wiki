<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI IAM — Users &amp; Groups</h1><h2>Overview</h2><p><strong>Users and Groups</strong> are core components of <strong>Identity and Access Management (IAM)</strong> in Oracle Cloud Infrastructure (OCI).</p><p>They help organizations control:</p><blockquote><p><strong>Who can access OCI and what they are allowed to do.</strong></p></blockquote><pre><code class="language-text">User → Group → IAM Policy → Compartment → Resource
</code></pre><hr><h2>1. What is a User?</h2><p>An <strong>OCI User</strong> represents an individual who needs access to Oracle Cloud resources or services.</p><p>A user may be:</p><ul><li><p>Cloud Administrator</p></li><li><p>Developer</p></li><li><p>Network Engineer</p></li><li><p>Database Administrator</p></li><li><p>DevOps Engineer</p></li><li><p>Auditor</p></li></ul><h3>Example</h3><pre><code class="language-text">User: Rahul
Role: Developer
Group: Developers
</code></pre><p>Creating the user alone does <strong>not</strong> automatically give Rahul permission to manage OCI resources.</p><p>His access depends on the <strong>groups and policies</strong> assigned to him.</p><hr><h2>2. What is a Group?</h2><p>A <strong>Group</strong> is a collection of users who require similar access permissions.</p><p>Instead of assigning permissions separately to every user, users with similar responsibilities are placed into a group.</p><h3>Example</h3><pre><code class="language-text">Developers Group
│
├── Rahul
├── Priya
└── Amit
</code></pre><p>An IAM policy can then grant permissions to the entire group.</p><pre><code class="language-text">Allow group Developers to manage instance-family
in compartment Development
</code></pre><h3>Meaning</h3><p>Every authorized member of the <strong>Developers</strong> group can manage compute-related resources in the <strong>Development</strong> compartment.</p><hr><h2>3. How Users, Groups and Policies Work Together</h2><pre><code class="language-text">          USERS
            │
     ┌──────┼──────┐
     │      │      │
   Rahul  Priya   Amit
     │      │      │
     └──────┼──────┘
            ↓
      DEVELOPERS GROUP
            ↓
         IAM POLICY
            ↓
 DEVELOPMENT COMPARTMENT
            ↓
     COMPUTE RESOURCES
</code></pre><p>The <strong>User identifies the person</strong>, the <strong>Group represents the team</strong>, and the <strong>Policy defines the permissions</strong>.</p><hr><h2>4. Enterprise Example</h2><p>Consider an organization with the following teams:</p><pre><code class="language-text">ABC COMPANY
│
├── Developers
│    ├── Rahul
│    └── Priya
│
├── Network-Admins
│    ├── Amit
│    └── Neha
│
└── Auditors
     └── Rohan
</code></pre><p>Different policies can be assigned according to job responsibilities.</p><h3>Developers</h3><pre><code class="language-text">Allow group Developers to manage instance-family
in compartment Development
</code></pre><h3>Network Administrators</h3><pre><code class="language-text">Allow group Network-Admins to manage virtual-network-family
in tenancy
</code></pre><h3>Auditors</h3><pre><code class="language-text">Allow group Auditors to inspect all-resources
in tenancy
</code></pre><p>This provides <strong>role-based and centralized access management</strong>.</p><hr><h2>5. User vs Group</h2>
User | Group
-- | --
Represents an individual identity | Represents a collection of users
Used for authentication | Used primarily for assigning common access
Can belong to one or more groups | Can contain multiple users
Receives permissions through assigned groups/policies | Policies grant permissions to the group
Example: rahul.dev | Example: Developers

<hr><h2>6. Why Groups Are Important</h2><p>Using groups helps organizations:</p><ul><li><p>Centralize permission management</p></li><li><p>Avoid assigning access individually</p></li><li><p>Apply consistent security controls</p></li><li><p>Implement <strong>least-privilege access</strong></p></li><li><p>Simplify onboarding and offboarding</p></li><li><p>Separate responsibilities between teams</p></li><li><p>Scale IAM administration efficiently</p></li></ul><hr><h2>7. Modern OCI IAM Structure</h2><p>In OCI tenancies using <strong>Identity Domains</strong>, users and groups are managed inside an identity domain.</p><pre><code class="language-text">OCI TENANCY
     │
     ↓
IDENTITY DOMAIN
     │
     ├── Users
     │
     └── Groups
            │
            ↓
       IAM Policies
            │
            ↓
       Compartments
            │
            ↓
         Resources
</code></pre><p>A new OCI tenancy includes a <strong>Default identity domain</strong>.</p><hr><h2>8. Important Default Groups</h2><h3>Administrators</h3><p>The <strong>Administrators</strong> group has broad administrative access to the OCI tenancy.</p><p>Membership should therefore be tightly controlled.</p><h3>All-Domain-Users</h3><p>Users created in an identity domain are automatically associated with the <strong>All-Domain-Users</strong> group for that domain.</p><hr><h2>9. Best Practices</h2><p>For professional OCI environments:</p><ul><li><p>Grant permissions to <strong>groups rather than individual users</strong></p></li><li><p>Follow the <strong>Principle of Least Privilege</strong></p></li><li><p>Create groups according to job responsibilities</p></li><li><p>Use meaningful group names such as:</p></li></ul><pre><code class="language-text">Developers
Database-Admins
Network-Admins
Security-Auditors
Read-Only-Users
</code></pre><ul><li><p>Avoid unnecessary membership in administrative groups</p></li><li><p>Regularly review group membership and IAM policies</p></li></ul><hr><h2>Easy Memory Model</h2><pre><code class="language-text">User        = Person
Group       = Team
Policy      = Permission Rule
Compartment = Work Area
Resource    = Cloud Asset
</code></pre><p>Or simply:</p><pre><code class="language-text">PERSON
   ↓
TEAM
   ↓
PERMISSION
   ↓
LOCATION
   ↓
RESOURCE
</code></pre><hr><h2>Key Takeaway</h2><blockquote><p><strong>OCI Users represent individual identities, while Groups organize users with similar responsibilities. IAM policies assigned to groups determine what those users can access and what actions they can perform on OCI resources.</strong></p></blockquote><h3>Interview Definition</h3><p><strong>A User is an individual identity in OCI, while a Group is a collection of users with similar access requirements. Permissions are commonly granted to groups through IAM policies, enabling centralized and scalable access management.</strong></p></body></html><!--EndFragment--> 
</body>
</html>

<img width="1536" height="1024" alt="ChatGPT Image Sep 21, 2026, 11_53_39 AM (1)" src="https://github.com/user-attachments/assets/35ed4331-5c61-4783-9430-db5ef4168db4" />

# How to create Users and Groups in OCI

a) Click on Burger menu

<img width="2718" height="1174" alt="image" src="https://github.com/user-attachments/assets/65d639a8-e89a-44fa-9901-f39f8b07be38" />

b) Click on **Identity & Security**

<img width="2620" height="1270" alt="image" src="https://github.com/user-attachments/assets/e52014ad-69b1-4e65-bc3a-6cb9ea8111d5" />

c) Click on **Domains** 

<img width="2620" height="1270" alt="image" src="https://github.com/user-attachments/assets/97e9e762-5ffd-4973-b00a-6bc634409bc4" />

d) Click on **Default**

<img width="2726" height="913" alt="image" src="https://github.com/user-attachments/assets/8bcaafce-62f1-4d6a-9223-d2828eda43de" />

e) Click on **User management**

<img width="2716" height="542" alt="image" src="https://github.com/user-attachments/assets/e95ff9bd-af98-449f-90cc-9697a8cdeaf4" />

f) Click on **create** 

<img width="2714" height="1418" alt="image" src="https://github.com/user-attachments/assets/165b1f4e-572a-4e2d-addc-0952c7e367ea" />

g) Fill the **details**

<img width="1787" height="988" alt="image" src="https://github.com/user-attachments/assets/3248bdb5-b6b1-45ad-ae3e-735af2f21b4f" />

h) Assign the group and click on **create**

<img width="2637" height="1174" alt="image" src="https://github.com/user-attachments/assets/02c55ee5-43d8-49a2-b890-0111c67631d9" />

## For creating **Groups**

i) Scroll down to **groups** in user management and click on **create**

<img width="2711" height="1504" alt="image" src="https://github.com/user-attachments/assets/45acdd0e-7471-43f0-a079-e45c22d51f27" />

j) Fill the details

<img width="1842" height="888" alt="image" src="https://github.com/user-attachments/assets/9cc902a6-7785-46b3-88af-2cad5f244750" />

k) Assign the user and click on **create**

<img width="2668" height="1362" alt="image" src="https://github.com/user-attachments/assets/ea242caf-0e1e-4305-a4fc-e4fde8fe3572" />

# Creating Users and Groups in OCI

## Overview

This guide demonstrates how to create **users and groups in Oracle Cloud Infrastructure (OCI)** by using the **Default identity domain**.

In OCI Identity and Access Management (IAM):

- A **user** represents an individual identity, such as an administrator, developer, or auditor.
- A **group** is a collection of users who require similar permissions.
- An **IAM policy** grants a group permission to access specified OCI resources.

> **Access model:** User → Group → IAM Policy → Compartment → Resource

---

## Prerequisites

Before starting, ensure that:

- You can sign in to the OCI Console.
- Your account has permission to manage users and groups in the identity domain.
- You have decided on clear names for the user and group.

> **Security note:** Avoid displaying personal email addresses, OCIDs, tenancy details, or other sensitive information in public screenshots.

---

## Part A — Open User Management

### Step 1: Open the Navigation Menu

Sign in to the OCI Console and select the **Navigation menu (☰)** in the upper-left corner.

<p align="center">
  <img src="https://github.com/user-attachments/assets/65d639a8-e89a-44fa-9901-f39f8b07be38" alt="Opening the OCI navigation menu" width="900">
</p>
<p align="center"><em>Figure 1 — OCI Navigation menu</em></p>

---

### Step 2: Select Identity & Security

From the Navigation menu, select **Identity & Security**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e52014ad-69b1-4e65-bc3a-6cb9ea8111d5" alt="Selecting Identity and Security in OCI" width="900">
</p>
<p align="center"><em>Figure 2 — Identity & Security section</em></p>

---

### Step 3: Open Domains

Under **Identity**, select **Domains**. Identity domains provide a centralized location for managing users, groups, authentication, and related settings.

<p align="center">
  <img src="https://github.com/user-attachments/assets/97e9e762-5ffd-4973-b00a-6bc634409bc4" alt="Opening Domains in OCI Identity and Security" width="900">
</p>
<p align="center"><em>Figure 3 — Domains option</em></p>

---

### Step 4: Select the Default Identity Domain

On the Domains page, select **Default**.

> In an enterprise environment containing multiple identity domains, select the domain in which the user or group should be created.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8bcaafce-62f1-4d6a-9223-d2828eda43de" alt="Selecting the Default identity domain in OCI" width="900">
</p>
<p align="center"><em>Figure 4 — Default identity domain</em></p>

---

### Step 5: Open User Management

On the domain details page, select **User management**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e95ff9bd-af98-449f-90cc-9697a8cdeaf4" alt="Opening User management in the OCI identity domain" width="900">
</p>
<p align="center"><em>Figure 5 — User management</em></p>

---

## Part B — Create a User

### Step 6: Start User Creation

In the **Users** section, select **Create user**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/165b1f4e-572a-4e2d-addc-0952c7e367ea" alt="Selecting Create user in OCI" width="900">
</p>
<p align="center"><em>Figure 6 — Create user option</em></p>

---

### Step 7: Enter the User Details

Complete the required fields displayed in the form, such as the user's **first name**, **last name**, **username**, and **email address**.

Use a consistent enterprise naming convention, for example:

```text
Username: mayuresh.tripathi
Email: mayuresh.tripathi@example.com
```

Review the values carefully because the username and email address may be used during sign-in, activation, and account recovery.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3248bdb5-b6b1-45ad-ae3e-735af2f21b4f" alt="Entering details in the OCI Create user form" width="900">
</p>
<p align="center"><em>Figure 7 — User details form</em></p>

---

### Step 8: Assign Group Membership and Create the User

Assign the user to the appropriate group according to the user's job responsibilities. Then select **Create**.

For example, a developer may be assigned to the **Developers** group, while a network engineer may be assigned to the **Network-Admins** group.

<p align="center">
  <img src="https://github.com/user-attachments/assets/02c55ee5-43d8-49a2-b890-0111c67631d9" alt="Assigning a group and creating an OCI user" width="900">
</p>
<p align="center"><em>Figure 8 — Group assignment and user creation</em></p>

### Verify the User

After creation, confirm that:

- The user appears in the **Users** list.
- The account status is correct.
- The intended group membership is displayed.
- The user receives any required activation or sign-in instructions.

---

## Part C — Create a Group

### Step 9: Start Group Creation

Return to **User management**, locate the **Groups** section, and select **Create group**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/45acdd0e-7471-43f0-a079-e45c22d51f27" alt="Selecting Create group in OCI User management" width="900">
</p>
<p align="center"><em>Figure 9 — Create group option</em></p>

---

### Step 10: Enter the Group Details

Enter a meaningful **group name** and **description** that clearly reflect the group's responsibilities.

Example:

```text
Group name: Developers
Description: Users responsible for managing development compute resources.
```

Prefer role-based names such as `Developers`, `Network-Admins`, `Database-Admins`, or `Security-Auditors`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9cc902a6-7785-46b3-88af-2cad5f244750" alt="Entering details in the OCI Create group form" width="900">
</p>
<p align="center"><em>Figure 10 — Group details form</em></p>

---

### Step 11: Assign Users and Create the Group

Select the users who should become members of the group. Review the membership and select **Create**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea242caf-0e1e-4305-a4fc-e4fde8fe3572" alt="Assigning users and creating an OCI group" width="900">
</p>
<p align="center"><em>Figure 11 — User assignment and group creation</em></p>

### Verify the Group

After creation, confirm that:

- The group appears in the **Groups** list.
- The group name and description are correct.
- The intended users appear as group members.

---

## Important: Group Membership Does Not Automatically Grant Resource Access

Creating a user and adding that user to a group establishes the identity structure. Access to OCI resources must still be granted through an appropriate **IAM policy**.

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

This policy allows members of the **Developers** group to manage compute-related resources in the **Development** compartment.

Follow the **principle of least privilege**: grant only the permissions required for each job role.

---

## Workflow Summary

```text
OCI Console
   ↓
Navigation Menu
   ↓
Identity & Security
   ↓
Domains
   ↓
Default Identity Domain
   ↓
User Management
   ├── Users → Create User → Enter Details → Assign Group → Create
   └── Groups → Create Group → Enter Details → Assign Users → Create
```

## Key Takeaway

> OCI users represent individual identities, while groups organize users with similar responsibilities. IAM policies assigned to groups determine what OCI resources those users can access and which actions they can perform.

---

*Note: OCI Console labels and page layouts may change over time. The IAM concepts and workflow remain the same, although the exact placement of controls may vary.*






