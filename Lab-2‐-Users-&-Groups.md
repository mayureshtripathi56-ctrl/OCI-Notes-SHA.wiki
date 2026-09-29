# **OCI IAM — Users & Groups**

## Overview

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

## Example — SHA Course Groups

At **SHA**, users can be placed in different groups according to the course assigned to them.

```text
Amit   → Cloud Group
Rahul  → Database Group
Neha   → Linux Group
Priya  → SQL Group
```

This keeps users organized and allows each group to receive the required permissions through **IAM policies**.

---

## 1. What is a User?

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

## 2. What is a Group?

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

## 3. How Users, Groups and Policies Work Together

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

## Users vs Groups

| User | Group |
| --- | --- |
| Represents an individual | Represents a collection of users |
| Used for sign-in and identity | Used to organize users |
| Can belong to one or more groups | Can contain multiple users |
| Receives access through group policies | Receives permissions through IAM policies |

---

## Why Groups Are Used

Groups make IAM management easier by helping to:

- Manage permissions centrally
- Avoid assigning permissions user by user
- Separate users according to their roles
- Apply consistent access controls
- Follow the **Principle of Least Privilege**
- Simplify user management

---

# **Creating Users and Groups in OCI**

This lab shows how to create **Users and Groups in OCI** through the **Default Identity Domain**.

---

## **Step 1: Open the Burger Menu**

Sign in to the OCI Console and click the **Burger Menu (☰)** in the upper-left corner.

![Step 1 - Open the Burger Menu](images/step-01-burger-menu.png)

---

## **Step 2: Open Identity & Security**

From the Burger Menu, click **Identity & Security**.

![Step 2 - Open Identity and Security](images/step-02-identity-security.png)

---

## **Step 3: Open Domains**

Under **Identity**, click **Domains**.

![Step 3 - Open Domains](images/step-03-domains.png)

---

## **Step 4: Select the Default Identity Domain**

On the Domains page, click **Default**.

![Step 4 - Select the Default Identity Domain](images/step-04-default-domain.png)

---

## **Step 5: Open User Management**

Inside the Default Identity Domain, click **User management**.

![Step 5 - Open User Management](images/step-05-user-management.png)

---

# **Create a User**

## **Step 6: Click Create User**

Under **Users**, click **Create user**.

![Step 6 - Click Create User](images/step-06-create-user.png)

---

## **Step 7: Enter User Details**

Enter the required user details:

- First Name
- Last Name
- Username
- Email Address

Example:

```text
Username: mayuresh.tripathi
Email: mayuresh.tripathi@example.com
```

![Step 7 - Enter User Details](images/step-07-user-details.png)

---

## **Step 8: Assign the User to a Group**

Select the required group for the user and click **Create**.

Example at SHA:

```text
Amit   → Cloud Group
Rahul  → Database Group
Neha   → Linux Group
Priya  → SQL Group
```

![Step 8 - Assign the User to a Group](images/step-08-assign-user-group.png)

---

# **Create a Group**

## **Step 9: Click Create Group**

Go to **User management → Groups** and click **Create group**.

![Step 9 - Click Create Group](images/step-09-create-group.png)

---

## **Step 10: Enter Group Details**

Enter the **Group Name** and **Description**.

Example:

```text
Group Name: Cloud-Students
Description: Users assigned to the Cloud course.
```

Other examples:

```text
Database-Students
Linux-Students
SQL-Students
```

![Step 10 - Enter Group Details](images/step-10-group-details.png)

---

## **Step 11: Assign Users to the Group**

Select the required users and click **Create**.

![Step 11 - Assign Users to the Group](images/step-11-assign-users.png)

---

## **Important**

Adding a user to a group does **not automatically give access to OCI resources**.

Access is provided through an appropriate **IAM Policy**.

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

---

## **Workflow Summary**

```text
OCI Console
     ↓
Burger Menu
     ↓
Identity & Security
     ↓
Domains
     ↓
Default Identity Domain
     ↓
User Management
     ↓
Users / Groups
     ↓
Create and Assign
     ↓
IAM Policy
     ↓
OCI Resources
```

## **Key Takeaway**

> **Users represent individual identities, Groups organize users with similar requirements, and IAM Policies define what those groups are allowed to access in OCI.**
