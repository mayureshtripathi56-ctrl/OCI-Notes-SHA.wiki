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

This lab shows how to create **Users and Groups in OCI** through an **Identity Domain**.

> **Note:** OCI may show either a **User management** tab or separate **Users** and **Groups** options inside the Identity Domain. The steps are the same.

---

## **Step 1: Open the Burger Menu**

Sign in to the OCI Console and click the **Burger Menu (☰)** in the upper-left corner.

![Step 1 - Open the Burger Menu](https://github.com/user-attachments/assets/65d639a8-e89a-44fa-9901-f39f8b07be38)

---

## **Step 2: Open Identity & Security**

From the Burger Menu, click **Identity & Security**.

![Step 2 - Open Identity and Security](https://github.com/user-attachments/assets/e52014ad-69b1-4e65-bc3a-6cb9ea8111d5)

---

## **Step 3: Open Domains**

Under **Identity**, click **Domains**.

![Step 3 - Open Domains](https://github.com/user-attachments/assets/97e9e762-5ffd-4973-b00a-6bc634409bc4)

---

## **Step 4: Select the Identity Domain**

On the Domains page, click the required domain.

For this lab, select **Default**.

![Step 4 - Select the Default Identity Domain](https://github.com/user-attachments/assets/8bcaafce-62f1-4d6a-9223-d2828eda43de)

---

## **Step 5: Open User Management**

On the Identity Domain details page, open **User management**.

If your OCI Console shows **Users** and **Groups** directly in the left menu, you can use those options instead.

![Step 5 - Open User Management](https://github.com/user-attachments/assets/e95ff9bd-af98-449f-90cc-9697a8cdeaf4)

---

# **Create a User**

## **Step 6: Click Create User**

In the **Users** section, click **Create** or **Create user**, depending on the Console layout.

![Step 6 - Create User](https://github.com/user-attachments/assets/165b1f4e-572a-4e2d-addc-0952c7e367ea)

---

## **Step 7: Enter User Details**

Enter the required user details such as:

- First Name
- Last Name
- Username
- Email Address

Example:

```text
Username: mayuresh.tripathi
Email: mayuresh.tripathi@example.com
```

![Step 7 - Enter User Details](https://github.com/user-attachments/assets/3248bdb5-b6b1-45ad-ae3e-735af2f21b4f)

---

## **Step 8: Assign the User to a Group**

Select the appropriate **Group** for the user and click **Create**.

Example at SHA:

```text
Amit   → Cloud Group
Rahul  → Database Group
Neha   → Linux Group
Priya  → SQL Group
```

![Step 8 - Assign User to Group](https://github.com/user-attachments/assets/02c55ee5-43d8-49a2-b890-0111c67631d9)

---

# **Create a Group**

## **Step 9: Click Create Group**

Open the **Groups** section and click **Create group**.

![Step 9 - Create Group](https://github.com/user-attachments/assets/45acdd0e-7471-43f0-a079-e45c22d51f27)

---

## **Step 10: Enter Group Details**

Enter a suitable **Group Name** and **Description**.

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

![Step 10 - Enter Group Details](https://github.com/user-attachments/assets/9cc902a6-7785-46b3-88af-2cad5f244750)

---

## **Step 11: Assign Users to the Group**

Select the users who should belong to the group and click **Create**.

![Step 11 - Assign Users to Group](https://github.com/user-attachments/assets/ea242caf-0e1e-4305-a4fc-e4fde8fe3572)

---

## **Important**

Creating a user and adding the user to a group does **not by itself give access to OCI resources**.

The group needs an appropriate **IAM Policy**.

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

## **Key Takeaway**

> **Users are individual identities, Groups organize users with similar requirements, and IAM Policies control what those groups can access in OCI.**
