# **How To Create Instance in OCI **

## Step1- Click on Burger Menu

<img width="2716" height="704" alt="Instance 1" src="https://github.com/user-attachments/assets/70de045d-b3d1-43eb-8b1a-9be8ead375a6" />

## Step2- Select **Compute** and click on **Instances**

<img width="1692" height="1160" alt="Instance 2" src="https://github.com/user-attachments/assets/c59122c6-d71e-4cce-bac7-96c2890852ee" />

## Step3-  Select **Right Compartment** . Here compartment selected is **ComputeandStorage** 

<img width="1608" height="1193" alt="Instance 3" src="https://github.com/user-attachments/assets/3e0ac243-1729-463e-b8d2-6e06b2b1d7ed" />

## Step3- Now create instance by selecting **Create button** 

<img width="2580" height="562" alt="Instance 4" src="https://github.com/user-attachments/assets/bbd006bf-f9dd-489a-8a2e-e8411d09b91f" />

## Step4- Fill the **Basic information** and choose the correct compartment.

<img width="1843" height="740" alt="Instance 5" src="https://github.com/user-attachments/assets/ea94a9a7-97ac-47ad-8c59-faca803c7d0b" />

<img width="1830" height="569" alt="Instance 6" src="https://github.com/user-attachments/assets/e23d1001-86c4-42ff-af68-f09686471aad" />

## Step5- Choose Correct **Availability Domain** as per client`s instruction . By default **AD1** is selected.

<img width="2666" height="720" alt="Instance 7" src="https://github.com/user-attachments/assets/ca798522-b84b-4f00-b9a7-ee88bfe4a698" />

## **Advanced options**

<img width="2658" height="827" alt="instance 8" src="https://github.com/user-attachments/assets/4af70a15-2935-4ef4-9b05-a57c05e3a395" />

### Capacity Types:- a) On-demand capacity:- Servers are charged as per usage and capacity can be enhanced based on requirements.
                     b) Preemptible capacity:- These are retired servers and can be destroyed any time from the source. Used for short term purposes like              
                                               testing.
                     c) Capacity Reservation:- Configuration of these servers are decided a year or six-months back and cannot be changed instantly or on                        
                                               short term notice.                                                                                            
                     d) Dedicated Hosts:- These servers are solely dedicated for individual clients and cannot be shared wih others. Generally big 
                                          companies or brands opt this service. 
                     e) Compute cluster:- These are advanced configurations with good memory and speed generally opted for AI workloads.

** By default we select On-demand capacity**

### Fault Domain- Choosen by Oracle unless any client`s specification

<img width="1649" height="174" alt="instance 9" src="https://github.com/user-attachments/assets/4b964448-a321-4c90-a906-8082142d9aca" />
<img width="1632" height="477" alt="Instance 10" src="https://github.com/user-attachments/assets/dc69f067-207b-4b72-8689-979ba6bc46c3" />

## Step6- Image and Shape

### Image:- Image is OS in OCI
### a) Click on change image to select the OS and build.

<img width="2437" height="761" alt="instance 11" src="https://github.com/user-attachments/assets/4bca561e-4ad3-4728-85ab-fca6d985c15c" />

### b) Select image and build:- 

<img width="2715" height="1040" alt="Instance 12" src="https://github.com/user-attachments/assets/8f25110b-30e1-4c6a-87a1-87cec45da50a" />
<img width="2079" height="995" alt="Instance 13" src="https://github.com/user-attachments/assets/f65b7981-f10c-4aba-a015-d87f81f29ea9" />

### ** Generally Oracle Linux is chosen compared to othe third party OS as it is cost friendly and backend is free. Also for build version which is not totally new or too old and just releases before the new one is choosen**

### c) Now select **create image** 

<img width="2109" height="1201" alt="Instance 14" src="https://github.com/user-attachments/assets/55f130fe-e30f-4104-94ce-18c964aed732" />

### Shape- It is the type of Processor, memory and Nos of CPU
### d) Select shape by Choosing **change shape**

<img width="1639" height="609" alt="Instance 15" src="https://github.com/user-attachments/assets/c590870e-f6f8-4d5f-b72a-1e5e767c384e" />
<img width="2697" height="1225" alt="instance 16" src="https://github.com/user-attachments/assets/b1936290-284a-4dd0-932b-596b708177d3" />

** We choose **Virtual machines** as we are creating virtually the service. Generally we choose AMD processor with flex option(Config. can be upgraded any time). Bare metal machine is the hardware option

<img width="2111" height="461" alt="instance 17" src="https://github.com/user-attachments/assets/46ed4f23-92db-4d22-b223-b420def4b15e" />

** Here we choose the **flex option** since it has upgrade option

<img width="2065" height="1083" alt="instance 19" src="https://github.com/user-attachments/assets/f9674651-403e-42ab-9062-f964e77270ee" />

** Here we can edit the configuration.

## e) Select change shape finally after choosing the parameters.

<img width="2131" height="692" alt="Instance 18" src="https://github.com/user-attachments/assets/97a6fd09-a3dc-4738-9d98-fdfe95f9a29c" />

## f) Now click on **Next **

<img width="2691" height="994" alt="Instance 20" src="https://github.com/user-attachments/assets/c79214a4-3f4c-483e-8f9f-b611dfc0ad5a" />

## g) Again click on **Next**

<img width="2688" height="1367" alt="Instance 21" src="https://github.com/user-attachments/assets/c59d2b29-e2d9-4810-bede-81787659b297" />

## h) Follow as below shown

<img width="2552" height="1112" alt="Instance 22" src="https://github.com/user-attachments/assets/5f50de9e-a724-496e-8d73-4a3601d7d510" />
<img width="1771" height="776" alt="Instance 23" src="https://github.com/user-attachments/assets/be21fd02-bf9a-44de-8f45-89c948b4c8da" />
<img width="2580" height="882" alt="Instance 24" src="https://github.com/user-attachments/assets/e9b0328a-c343-423f-b0f9-390c9be93ec4" />

## i) Keep the below parameters unchanged i.e. default

<img width="1642" height="593" alt="instance 25" src="https://github.com/user-attachments/assets/f90809e4-14f3-4af6-bee6-2bc6bb8bdd1c" />

## j) SSH Keys
# SSH Keys in OCI

**SSH (Secure Shell)** is a secure way to access a Linux server or OCI instance remotely.

Instead of using a password, SSH can use a **key pair**.

A key pair has:

- **Public Key**
- **Private Key**

## Simple Lock and Key Example

Think of it like this:

```text
Public Key  = Lock 🔒
Private Key = Key 🔑
```

The **public key (lock)** is kept on the server.

The **private key (key)** stays with you.

When you try to access the server, SSH checks:

> “Does this private key fit the public-key lock?”

If it matches:

**Access is allowed ✅**

If it does not match:

**Access is denied ❌**

## Role of SSH

SSH acts like a **secure door between you and the server**.

```text
You 🔑  -------- SSH secure connection -------->  Server 🔒
```

So, in simple terms:

> **SSH provides the secure connection.**  
> **Public key acts like the lock.**  
> **Private key acts like the key used to open that lock.**

### Easy Rule

**Public Key → stays on the server 🔒**  
**Private Key → stays with you 🔑**

## k) Select "**Generate a key pair for me**" among the options 

<img width="1807" height="698" alt="Instance 26" src="https://github.com/user-attachments/assets/daabc0aa-1693-4572-8c6c-d1a80728c9dd" />

## l) Now click on **Next**

<img width="2692" height="1137" alt="Instance 27" src="https://github.com/user-attachments/assets/17a32ef8-f990-4aba-8f47-ba9ffb6a23c6" />

## m) Keep the storage options unchanged and finally click on **next**

<img width="1920" height="953" alt="Instance 28" src="https://github.com/user-attachments/assets/7cc5d2cd-7fde-49ee-8b85-ea381b461902" />
<img width="2686" height="1003" alt="Instance 29" src="https://github.com/user-attachments/assets/ea847a43-f12f-412a-a802-c89e162f54bb" />

## n) Review the details instance to be created

<img width="2706" height="1066" alt="Instance 30" src="https://github.com/user-attachments/assets/b0b86e94-ee8b-4630-82e7-70c8ea594d01" />

## o) Finally Click on Create option

<img width="2709" height="1379" alt="Instance 31" src="https://github.com/user-attachments/assets/f0ef0e0c-2cff-44a9-8312-8e1d50007ada" />

## p) After creation we will get a page showing details of server created.

<img width="2625" height="1159" alt="Instance 32" src="https://github.com/user-attachments/assets/78cfc003-56ef-445c-a9ee-67a5fb71fdcb" />

















 

