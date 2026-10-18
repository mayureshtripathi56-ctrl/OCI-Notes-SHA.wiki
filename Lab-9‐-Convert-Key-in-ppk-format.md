
# PEM and PPK Key Formats

The following illustrated guide explains how to convert an existing SSH private key from **PEM format to PPK format** using PuTTYgen.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/puttygen-pem-to-ppk.png" alt="PEM to PPK Key Conversion Guide using PuTTYgen" width="900">
</p>


SSH private keys can be stored in different file formats. Two common formats used while working with OCI Linux instances are **PEM** and **PPK**.

## **PEM Format**

**PEM = Privacy-Enhanced Mail**

- File extension: **`.pem`**
- Commonly used with **OpenSSH, Linux, macOS, and OCI**
- Often used to store a **private SSH key**

> **PEM → commonly used with OpenSSH / Linux / OCI**

## **PPK Format**

**PPK = PuTTY Private Key**

- File extension: **`.ppk`**
- Mainly used with **PuTTY on Windows**
- Stores the private key in PuTTY's key format
- A PEM/OpenSSH private key can be converted to PPK using **PuTTYgen**

> **PPK → commonly used with PuTTY / Windows**

### **In Short**

```text
PEM → OpenSSH / Linux / OCI
PPK → PuTTY / Windows
```

---

# **Convert a Private Key to PPK Format Using PuTTYgen**

PuTTY uses the **PPK** private-key format. When an OCI private key is available in PEM/OpenSSH format, **PuTTYgen** can be used to load the existing key and save it as a `.ppk` file.

> **Important:** This process converts an existing private key. Do **not** click **Generate**, because that creates a new key pair.

---

## **Step 1: Open PuTTYgen and Load the Existing Key**

Open **PuTTYgen** and click **Load** under **Load an existing private key file**.

![Step 1 - Load existing private key](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-step-01-load.png)

---

## **Step 2: Select the Private Key**

Browse to the folder where the OCI private key is stored.

Select the **private key file** and click **Open**.

The private key may have an extension such as:

```text
.pem
.key
```

![Step 2 - Select private key](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-step-02-select-private-key.png)

---

## **Step 3: Confirm the Key Import**

After the private key is loaded, PuTTYgen may display a confirmation message.

Click **OK** to continue.

---

## **Step 4: Save the Private Key**

After the key is loaded in PuTTYgen, click **Save private key**.

![Step 4 - Save private key](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-step-04-save-private-key.png)

---

## **Step 5: Confirm the Warning**

If no passphrase has been entered, PuTTYgen displays a warning asking whether the private key should be saved without a passphrase.

Click **Yes** to continue if saving without a passphrase is intended.

![Step 5 - Confirm warning](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/putty-step-05-confirm-warning.png)

> A passphrase can be added for additional protection. If one is used, it will be required when the key is used.

---

## **Step 6: Save the PPK File**

Choose the required location and enter a suitable file name.

Example:

```text
PrivatekeyforServer1.ppk
```

Confirm that the file type is **PuTTY Private Key Files (`*.ppk`)**, and then click **Save**.

![Step 6 - Save PPK file](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/putty-step-06-save-ppk-corrected.png)


---

## **Process Flow**

```text
OCI Private Key
      ↓
Open PuTTYgen
      ↓
Load Existing Private Key
      ↓
Select PEM / KEY File
      ↓
Confirm Import
      ↓
Save Private Key
      ↓
Confirm Warning
      ↓
Save as .PPK
      ↓
Use with PuTTY
```

---

## **Key Takeaway**

> **PEM/OpenSSH private keys are commonly used with Linux and OCI, while PuTTY on Windows commonly uses the PPK format. PuTTYgen converts the existing private key without creating a new key pair.**

> **Keep private-key files secure and do not share them.**


