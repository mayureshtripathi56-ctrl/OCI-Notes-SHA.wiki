# **Creating an Instance in OCI**

## Overview

An **OCI Compute Instance** is a cloud server used to run an operating system, applications, and other workloads.

During instance creation, the main settings include the **compartment, availability domain, image, shape, networking, SSH keys, and storage**.

> **Note:** The screenshots below are the original OCI Console captures. Existing red boxes, arrows, labels, and written notes have been preserved exactly as captured.


---

## **Step 1: Open the Burger Menu**

Open the **Burger Menu (☰)** from the OCI Console.

![Open Burger Menu](https://github.com/user-attachments/assets/70de045d-b3d1-43eb-8b1a-9be8ead375a6)

---

## **Step 2: Open Compute Instances**

Select **Compute** and then click **Instances**.

![Compute and Instances](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-02.png)

---

## **Step 3: Select the Required Compartment**

Select the compartment in which the instance will be created.

For this lab:

```text
ComputeandStorage
```

![Select ComputeandStorage Compartment](https://github.com/user-attachments/assets/3e0ac243-1729-463e-b8d2-6e06b2b1d7ed)

---

## **Step 4: Create the Instance**

Click **Create instance**.

![Create Instance](https://github.com/user-attachments/assets/bbd006bf-f9dd-489a-8a2e-e8411d09b91f)

---

## **Step 5: Basic Information**

Enter the instance name and confirm the compartment.

For this lab:

```text
Name: Server1
Compartment: ComputeandStorage
```

![Basic Information](https://github.com/user-attachments/assets/ea94a9a7-97ac-47ad-8c59-faca803c7d0b)

![Instance Name and Compartment](https://github.com/user-attachments/assets/e23d1001-86c4-42ff-af68-f09686471aad)

---

## **Step 6: Availability Domain**

Select the required **Availability Domain** as per the requirement.

For this lab, **AD 1** is selected.

![Availability Domain](https://github.com/user-attachments/assets/ca798522-b84b-4f00-b9a7-ee88bfe4a698)

---

## **Step 7: Advanced Options – Capacity Type**

The available capacity types are:

- **On-demand capacity** – Servers are charged as per usage and capacity can be increased based on requirements.
- **Preemptible capacity** – These are retired servers and can be destroyed at any time from the source. They are used for short-term purposes such as testing.
- **Capacity reservation** – The server configuration is decided six months or one year in advance and cannot be changed instantly or on short notice.
- **Dedicated host** – These servers are dedicated to individual clients and are not shared with others. Large companies or brands generally opt for this service.
- **Compute cluster** – These are advanced configurations with good memory and speed, generally used for AI workloads.

For this lab, **On-demand capacity** is selected.

![Capacity Type Options](https://github.com/user-attachments/assets/4af70a15-2935-4ef4-9b05-a57c05e3a395)

---

## **Step 8: Fault Domain**

The **Fault Domain** can be chosen by Oracle unless there is a specific requirement.

![Fault Domain](https://github.com/user-attachments/assets/4b964448-a321-4c90-a906-8082142d9aca)

The available Fault Domain options can also be selected manually.

![Fault Domain Options](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-10.png)

---

# **Image and Shape**

## **Step 9: Select the Image**

An **Image** represents the operating system used by the OCI instance.

Click **Change image** to select the operating system and build.

![Change Image](https://github.com/user-attachments/assets/4bca561e-4ad3-4728-85ab-fca6d985c15c)

Different operating systems are available.

![Operating System Options](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-12.png)

For this lab, **Oracle Linux 9** is selected.

![Oracle Linux 9](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-13.png)

Oracle Linux is generally preferred compared with third-party operating systems because it is cost-friendly and its backend is free. For the build version, a version that is neither very new nor very old is preferred.

After selecting the image, click **Select image**.

![Select Image](https://github.com/user-attachments/assets/55f130fe-e30f-4104-94ce-18c964aed732)

---

## **Step 10: Select the Shape**

A **Shape** represents the processor type, memory, and number of CPUs assigned to the instance.

Click **Change shape**.

![Change Shape](https://github.com/user-attachments/assets/c590870e-f6f8-4d5f-b72a-1e5e767c384e)

For this lab, **Virtual Machine** is selected because the service is being created virtually.

The **AMD** processor family with the **Flex** option is selected because the configuration can be upgraded later. **Bare Metal Machine** is the hardware option.

![Virtual Machine and AMD Shape Series](https://github.com/user-attachments/assets/b1936290-284a-4dd0-932b-596b708177d3)

The **Flex** option is selected.

![Flex Shape](https://github.com/user-attachments/assets/46ed4f23-92db-4d22-b223-b420def4b15e)

After choosing the required parameters, click **Select shape**.

![Select Shape](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-18.png)

The configuration can be edited according to the requirement.

![OCPU and Memory Configuration](https://github.com/user-attachments/assets/f9674651-403e-42ab-9062-f964e77270ee)

After completing the basic settings, click **Next**.

![Continue from Basic Information](https://github.com/user-attachments/assets/c79214a4-3f4c-483e-8f9f-b611dfc0ad5a)

---

## **Step 11: Security**

Review the available security settings.

For this lab, the required settings are kept unchanged and **Next** is selected.

![Security Settings](https://github.com/user-attachments/assets/c59d2b29-e2d9-4810-bede-81787659b297)

---

# **Networking**

## **Step 12: Select the VCN and Subnet**

Under Networking, select the existing **Virtual Cloud Network (VCN)**.

The screen also provides the option to specify an **OCID**, which is the unique address/identifier of OCI services, compartments, and other resources.

![Networking Options](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-22.png)

For this lab:

```text
VCN Compartment: networkcompartment
VCN: Flipnetwork
Subnet Compartment: networkcompartment
Subnet: public subnet-Flipnetwork (regional)
```

![VCN and Subnet Selection](https://github.com/user-attachments/assets/be21fd02-bf9a-44de-8f45-89c948b4c8da)

---

## **Step 13: Private IPv4 Address**

Keep **Automatically assign private IPv4 address** selected.

![Private IPv4 Address Assignment](https://github.com/user-attachments/assets/e9b0328a-c343-423f-b0f9-390c9be93ec4)

---

## **Step 14: Public IPv4 Address**

Keep the required Public IPv4 settings.

For this lab, **Automatically assign public IPv4 address** is enabled.

![Public IPv4 Address Assignment](https://github.com/user-attachments/assets/f90809e4-14f3-4af6-bee6-2bc6bb8bdd1c)

---

# **SSH Keys**

## **SSH Keys in OCI**

**SSH (Secure Shell)** is a secure way to access a Linux server or OCI instance remotely.

Instead of using a password, SSH can use a **key pair**:

- **Public Key**
- **Private Key**

### **Simple Lock and Key Example**

```text
Public Key  = Lock 🔒
Private Key = Key 🔑
```

The **public key (lock)** is kept on the server.

The **private key (key)** stays with the user.

When access is attempted, SSH checks whether the private key matches the public key.

```text
User 🔑  -------- SSH Secure Connection -------->  Server 🔒
```

### **Step 15: Generate the SSH Key Pair**

Select:

```text
Generate a key pair for me
```

The key pair is generated while creating the first instance and the same keys can be used for later instances when required.

Download the **private key** and **public key**.

![Generate SSH Key Pair](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-26.png)

After saving the keys, click **Next**.

![Continue from Networking](https://github.com/user-attachments/assets/17a32ef8-f990-4aba-8f47-ba9ffb6a23c6)

---

# **Storage**

## **Step 16: Review Storage Settings**

Keep the storage options unchanged for this lab.

![Boot Volume Settings](https://github.com/user-attachments/assets/7cc5d2cd-7fde-49ee-8b85-ea381b461902)

No additional Block Volume is attached.

Click **Next**.

![Storage and Next](https://github.com/user-attachments/assets/ea847a43-f12f-412a-a802-c89e162f54bb)

---

# **Review and Create**

## **Step 17: Review the Instance Details**

Review the complete instance configuration before creation.

![Review Instance Configuration](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-30.png)

---

## **Step 18: Create the Instance**

Click **Create**.

![Create Instance](https://github.com/user-attachments/assets/f0ef0e0c-2cff-44a9-8312-8e1d50007ada)

---

## **Step 19: Instance Creation Status**

After creation, the instance details page shows the server status.

The instance initially appears in **Provisioning** state, and the **Work requests** section shows the progress.

![Instance Provisioning Status](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-instance-prof-32.png)

---

## **Process Flow**

```text
Burger Menu
     ↓
Compute
     ↓
Instances
     ↓
Select Compartment
     ↓
Create Instance
     ↓
Basic Information
     ↓
Availability Domain
     ↓
Capacity Type / Fault Domain
     ↓
Image
     ↓
Shape
     ↓
Security
     ↓
Networking
     ↓
SSH Keys
     ↓
Storage
     ↓
Review
     ↓
Create
     ↓
Provisioning
```
