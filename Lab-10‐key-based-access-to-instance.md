# **Key-Based Access to an OCI Instance Using PuTTY**

## Overview

PuTTY can be used to access an OCI Linux instance remotely through **SSH key-based authentication**.

For this connection, the required details are:

- **Public IP address** of the OCI instance
- **Private key in PPK format**
- **Username** of the instance

For this lab, the username used is:

```text
opc
```

![PuTTY Access Overview](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-overview.png)

---

## **Step 1: Open PuTTY**

Open the **PuTTY** application.

The instance Public IP will be entered in the **Host Name (or IP address)** field.

Keep the default SSH port:

```text
22
```

![Open PuTTY](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-01-open-putty.png)

---

## **Step 2: Get the Public IP from OCI**

Open the **Instances** page in the OCI Console.

Select the correct compartment and identify the required server.

For this lab:

```text
Compartment: ComputeandStorage
Instance: Server1
Public IP: 129.159.169.197
```

![Get Public IP from OCI](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-02-public-ip.png)

---

## **Step 3: Enter the Public IP in PuTTY**

Enter the instance **Public IP** in the **Host Name (or IP address)** field.

Keep:

```text
Port: 22
Connection type: SSH
```

![Enter Public IP in PuTTY](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-03-enter-public-ip.png)

---

## **Step 4: Open SSH Credentials**

From the left-side PuTTY menu:

```text
Connection
   ↓
SSH
   ↓
Auth
   ↓
Credentials
```

Select **Credentials** under **Auth**.

The **Private key file for authentication** option is available on this page.

![Open SSH Credentials](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-04-ssh-credentials.png)

---

## **Step 5: Select the Private Key**

Click **Browse** and select the required **PPK private key**.

Once selected, the key path appears in the **Private key file for authentication** field.

![Select Private Key](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-05-select-private-key.png)

---

## **Step 6: Open the SSH Session**

After the Public IP and private key are configured, click **Open**.

![Open SSH Session](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-06-open-session.png)

---

## **Step 7: Login to the Instance**

A terminal window opens and asks for the login username.

For this Oracle Linux instance, enter:

```text
opc
```

After successful key authentication, the command prompt is displayed.

![Login to OCI Instance](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-access-07-login-opc.png)

---

## **Process Flow**

```text
OCI Instance
     ↓
Get Public IP
     ↓
Open PuTTY
     ↓
Enter Public IP
     ↓
SSH → Auth → Credentials
     ↓
Select PPK Private Key
     ↓
Open Session
     ↓
Login as opc
     ↓
Remote Access to Instance
```

---

## **Key Takeaway**

> **PuTTY uses the instance Public IP and the PPK private key to establish key-based SSH access to the OCI Linux instance.**
