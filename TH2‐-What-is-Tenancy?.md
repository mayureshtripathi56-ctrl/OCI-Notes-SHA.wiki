# OCI Tenancy 

## What is a Tenancy?

A **Tenancy** is your organization’s **main account and highest-level container in Oracle Cloud Infrastructure (OCI)**.

When you create an OCI account, Oracle creates a **secure and isolated tenancy** for you. It is also called the **Root Compartment** because everything in your OCI environment ultimately belongs under it.

### Simple definition

> **Tenancy = Your complete private space inside Oracle Cloud.**

---

## 🏢 Easy Real-Life Example

Imagine **Oracle Cloud is a large office complex**.

Your company rents one complete office building.

**That building = Your Tenancy**

Inside the building, you create different rooms for different teams.

**Rooms = Compartments**

Inside those rooms, you keep computers, networks, databases and storage.

**Those items = OCI Resources**

```text
            ☁️ ORACLE CLOUD
                  │
          ┌───────▼────────┐
          │  ABC COMPANY   │
          │    TENANCY     │
          │ Root Compartment│
          └───────┬────────┘
                  │
       ┌──────────┼──────────┐
       │          │          │
       ▼          ▼          ▼
   DEV Room   TEST Room   PROD Room
  Compartment Compartment Compartment
       │                       │
   🖥 VM                     🖥 VM
   💾 Storage                🗄 Database
   🌐 Network                🌐 Network
```

---

## Example

Suppose a company named **ABC Learning Pvt. Ltd.** opens an OCI account.

Oracle creates:

```text
ABC-Learning-Tenancy
        │
        ├── Development Compartment
        │      ├── Compute VM
        │      └── Block Storage
        │
        ├── Testing Compartment
        │      └── Test Server
        │
        └── Production Compartment
               ├── Production VM
               ├── Database
               └── VCN
```

So:

**ABC-Learning-Tenancy** → Complete cloud account
**Development / Testing / Production** → Compartments
**VM / Database / Storage / VCN** → Resources

---

## 🔐 What does a Tenancy contain?

A tenancy can contain:

* 👤 **Users**
* 👥 **Groups**
* 📜 **IAM Policies**
* 📁 **Compartments**
* 🖥 **Compute Instances**
* 💾 **Storage**
* 🌐 **VCNs and Networks**
* 🗄 **Databases**

OCI compartments are used to organize these resources and control who can access them.

---

## 🔑 Tenancy and IAM

Think of IAM policies as the **security rules of your building**.

Example:

```text
TENANCY
   │
   ├── Group: Developers
   │
   ├── Group: Network-Team
   │
   └── Group: Administrators
          │
          ▼
      IAM POLICIES
          │
          ▼
Decide who can access which resources.
```

For example:

```text
Allow group Developers
to manage instances
in compartment Development
```

This means the **Developers group** can manage compute instances inside the **Development compartment**.

---

## 🌍 Tenancy vs Region

A tenancy is **not the same thing as a Region**.

```text
TENANCY
"MyCompany"
      │
      ├── Mumbai Region
      │
      ├── Hyderabad Region
      │
      └── Frankfurt Region
```

A tenancy has a **Home Region**, but it can be subscribed to additional OCI regions.

---

## 🧠 Easy Memory Trick

```text
Oracle Cloud = Big City ☁️

Tenancy      = Your Building 🏢
Compartments = Rooms 🚪
Resources    = Things inside rooms 🖥️
Users        = People 👨‍💻
Groups       = Teams 👥
Policies     = Security permissions 🔐
```

### One-line exam/interview definition

**An OCI Tenancy is a secure and isolated root compartment created for an organization in Oracle Cloud, under which its users, groups, compartments, policies and cloud resources are organized and managed.**

<img width="1536" height="1024" alt="ChatGPT Image Sep 20, 2026, 11_57_08 PM" src="https://github.com/user-attachments/assets/da9c0002-07ec-4da1-b7ab-412d55e63219" />

