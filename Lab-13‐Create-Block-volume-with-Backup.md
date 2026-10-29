# OCI Block Volume — Creation, Attachment and Linux Configuration

This lab explains **Block Volume storage in Oracle Cloud Infrastructure (OCI)** and demonstrates how to **create a Block Volume, attach it to an instance through the OCI Console, connect it through PuTTY, configure Linux LVM and mount the storage permanently**.

**Lab configuration**

| Setting | Value used in this lab |
|---|---|
| Region | US East (Ashburn) |
| Availability Domain | AD-1 (`wIYK:US-ASHBURN-AD-1` as shown in the Console) |
| Compartment — Instance and Block Volume | **`ComputeandStorage`** |
| Compute Instance | `hub_server1` |
| Block Volume | `server1_bv` |
| Volume size | **50 GB** |
| Volume performance | **10 VPUs/GB (Balanced)** |
| Backup policy | **Gold** |
| Encryption | **Oracle-managed key** |
| Attachment / access type | **iSCSI / Read/Write** |
| Disk and partition | `/dev/sdb` → `/dev/sdb1` |
| Physical Volume (PV) | `/dev/sdb1` |
| Volume Group (VG) | `vg_u01` |
| Logical Volume (LV) | `lv_u01` |
| File system / mount point | `ext4` / `/u01` |

> **Important for this lab:** The **Compute Instance and the Block Volume must be created in the same compartment (`ComputeandStorage`)**, and they must be in the **same region and Availability Domain**. These are the settings followed throughout the screenshots and procedure.

---

## Understanding Boot Volume and Block Volume

In this lab, we use two types of OCI block storage: **Boot Volume** and **Block Volume**.

**Boot Volume** contains the operating system and the files needed to start the server. As the operating-system files occupy part of this storage, the remaining space for additional data and applications may be limited. **A Boot Volume is persistent disk storage, not RAM**; RAM is the server's temporary working memory.

**Block Volume** is an **additional virtual hard disk** attached to a Compute Instance. It provides extended storage for **data, application data and files**, independently of the server's operating-system storage. Block Volume is an **independent OCI storage service**.

**Why Block Volumes are useful**

- **Separation of storage:** Application data is stored separately from the operating-system files.
- **Data continuity:** If the server fails or needs to be replaced, the Block Volume can be detached and reattached to another compatible server. Its data remains on the volume, provided the volume itself is intact. A new server can access the existing data after the volume is connected and mounted.
- **Flexible sizing:** Choose the required volume capacity at creation. Capacity can be **increased later**, but an existing Block Volume **cannot simply be reduced in size**. Assess present and future storage needs carefully.
- **Separate application storage:** Different applications or teams can be assigned separate Block Volumes to simplify storage allocation and management.
- **Multiple volumes:** More than one Block Volume can be attached to a server. The maximum cited here is **32 volumes**, although the applicable limit depends on the instance shape and attachment configuration.

> **Note:** A separate Block Volume helps protect data from certain instance failures, but it is **not a substitute for backups**.

**Three major stages of this lab**

1. **Create the Block Volume** in the OCI Console.
2. **Attach the Block Volume to the server**, so the OCI instance is associated with the additional storage.
3. **Prepare and mount the storage in Linux**, so applications can access it through a file-system directory.

**What mounting involves**

| Stage | Meaning |
|---|---|
| **Create a partition** | Allocate space inside the Block Volume. This lab uses nearly the entire 50 GB disk as a single partition, rather than dividing it into several partitions. |
| **Create a Physical Volume (PV)** | Create a storage unit on the prepared disk partition. It provides disk space that LVM can manage for storing application data after a file system is set up. |
| **Create a Volume Group (VG)** | Combine one or more Physical Volumes into a single pool of storage space. This makes it easier to manage storage for an application instead of handling several separate disks. |
| **Create a Logical Volume (LV)** | Create a logical partition or allocated storage area from the Volume Group. A file system is created on it for storing data, and it can be resized or moved as needed. |
| **Format the Logical Volume** | Create a file system on the LV so Linux can organize files and folders. This lab uses **ext4**. |
| **Mount the Logical Volume** | Attach the file system to a directory under the Linux root directory `/`, making the storage available at a defined path such as `/u01`. |

**Helpful distinction:** Creating a **partition** with `fdisk`, preparing **LVM** with `pvcreate`/`vgcreate`/`lvcreate`, and creating a **file system** with `mkfs.ext4` are separate operations. All three are performed in this lab.

---

## Part A — Create a Block Volume in the OCI Console

**Step 1 — Open the OCI Navigation menu.** Sign in to the OCI Console and select the **Navigation menu (☰)** at the upper-left corner.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-01-oci-console-open-the-navigation-burger-menu.png" alt="Figure 1: OCI Console — Open the navigation (burger) menu" width="850">
</p>

<p align="center"><em>Figure 1 — OCI Console — Open the navigation (burger) menu</em></p>

**Step 2 — Select Storage.** From the navigation menu, click **Storage**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-02-navigation-menu-storage.png" alt="Figure 2: Navigation menu — Storage" width="850">
</p>

<p align="center"><em>Figure 2 — Navigation menu — Storage</em></p>

**Step 3 — Open Block Volumes.** Under the **Block Storage** section, click **Block Volumes**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-03-storage-block-volumes.png" alt="Figure 3: Storage — Block Volumes" width="850">
</p>

<p align="center"><em>Figure 3 — Storage — Block Volumes</em></p>

**Step 4 — Choose the correct compartment.** Under **Applied filters**, select **`ComputeandStorage`**, the same compartment used for the server in this procedure.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-04-applied-filters-select-computeandstorage.png" alt="Figure 4: Applied filters — Select ComputeandStorage" width="850">
</p>

<p align="center"><em>Figure 4 — Applied filters — Select ComputeandStorage</em></p>

**Step 5 — Click Create block volume.** This opens the Block Volume creation form.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-05-select-create-block-volume.png" alt="Figure 5: Select Create block volume" width="850">
</p>

<p align="center"><em>Figure 5 — Select Create block volume</em></p>

**Step 6 — Enter the volume details.** Enter a suitable name and confirm the **compartment, region and Availability Domain**. For this lab:

- **Name:** `server1_bv`
- **Create in compartment:** `ComputeandStorage`
- **Availability Domain:** `wIYK:US-ASHBURN-AD-1`
- **Region:** US East (Ashburn)

We follow a simple naming convention using **lowercase letters and no spaces**. Confirm that the Block Volume and instance use the **same compartment and AD**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-06-enter-name-compartment-and-availability-domain.png" alt="Figure 6: Enter name, compartment and Availability Domain" width="850">
</p>

<p align="center"><em>Figure 6 — Enter name, compartment and Availability Domain</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-07-completed-name-and-ad-selection-for-server1-bv.png" alt="Figure 7: Completed name and AD selection for server1_bv" width="850">
</p>

<p align="center"><em>Figure 7 — Completed name and AD selection for server1_bv</em></p>

**Step 7 — Select the Block Volume size and performance.** Under **Volume size and performance**, there are **Default** and **Custom** choices. The Default screenshot displays **1024 GB**, Balanced performance, **25,000 IOPS** and **480 MB/s throughput**. These are values displayed for the default option, **not the chosen 50 GB lab size**.

Choose **Custom** and set:

- **Volume size:** `50 GB`
- **Target volume performance:** `10 VPUs/GB (Balanced)` — the default Balanced performance level selected in the lab
- **Performance-based auto-tune:** Off (as shown)

**Why this setting matters:** Choose volume size according to the application requirement. OCI supports increasing the volume size later, but does not support simply shrinking the existing Block Volume. **IOPS** is the number of input/output operations per second; **throughput** is the amount of data transferred per second.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-08-volume-size-and-performance-default-and-custom-options.png" alt="Figure 8: Volume size and performance — Default and Custom options" width="850">
</p>

<p align="center"><em>Figure 8 — Volume size and performance — Default and Custom options</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-09-custom-50-gb-block-volume-with-balanced-performance.png" alt="Figure 9: Custom 50 GB Block Volume with Balanced performance" width="850">
</p>

<p align="center"><em>Figure 9 — Custom 50 GB Block Volume with Balanced performance</em></p>

**Step 8 — Choose a backup policy.** In **Backup policies**, choose the appropriate backup-policy compartment and select **Gold** from the Oracle-defined policies.

The three backup-policy levels discussed in the lab are:

| Backup policy | Backup frequency |
|---|---|
| **Bronze** | Monthly (and yearly backups under the Oracle-defined schedule) |
| **Silver** | Weekly and monthly (and yearly backups under the Oracle-defined schedule) |
| **Gold** | Daily, weekly and monthly (and yearly backups under the Oracle-defined schedule) |

**Gold policy details displayed in the screenshots:**

| Frequency | Schedule | Retention |
|---|---|---|
| Daily | Midnight | 7 days |
| Weekly | Sunday at midnight | 4 weeks |
| Monthly | 1st day of the month at midnight | 12 months |
| Yearly | First part of January | 5 years |

**Gold is generally preferred in this lab for high-priority applications**, because it provides more frequent backup points. A backup policy protects data through saved recovery points; it does not guarantee that changes made after the most recent successful backup are included.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-10-open-the-backup-policy-selection.png" alt="Figure 10: Open the backup policy selection" width="850">
</p>

<p align="center"><em>Figure 10 — Open the backup policy selection</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-11-gold-backup-policy-selected-showing-scheduled-backups.png" alt="Figure 11: Gold backup policy selected, showing scheduled backups" width="850">
</p>

<p align="center"><em>Figure 11 — Gold backup policy selected, showing scheduled backups</em></p>

**Step 9 — Review cross-AD/region replication.** This option provides **asynchronous replication** of a Block Volume to another supported Availability Domain or region. It may help in disaster recovery or protecting against an outage at a location.

For this lab, **leave the option disabled**, as shown in the screenshot. **Replication and backups are different features.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-12-cross-ad-region-replication-option.png" alt="Figure 12: Cross AD/region replication option" width="850">
</p>

<p align="center"><em>Figure 12 — Cross AD/region replication option</em></p>

**Step 10 — Choose volume encryption.** OCI provides two key-management choices:

- **Oracle-managed keys:** Oracle manages the encryption keys. **Selected in this lab.**
- **Customer-managed keys:** The customer manages encryption keys through an appropriate key-management service, according to company security policy.

In the lab, **Oracle-managed keys** are selected. For an organization, the choice depends on the company's security and key-management requirements.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-13-volume-encryption-oracle-managed-versus-customer-managed-keys.png" alt="Figure 13: Volume encryption — Oracle-managed versus customer-managed keys" width="850">
</p>

<p align="center"><em>Figure 13 — Volume encryption — Oracle-managed versus customer-managed keys</em></p>

**Step 11 — Create the Block Volume.** Keep **View detail page after this block volume is created** selected and click **Create block volume**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-14-review-settings-and-click-create-block-volume.png" alt="Figure 14: Review settings and click Create block volume" width="850">
</p>

<p align="center"><em>Figure 14 — Review settings and click Create block volume</em></p>

**Step 12 — Verify the Block Volume details.** After creation, open the volume details and review the information shown in the screenshots:

- **Block Volume:** `server1_bv`
- **Compartment:** `ComputeandStorage` (under `hub_compartment` in the displayed hierarchy)
- **Availability Domain:** AD-1
- **Size:** 50 GB
- **Encryption:** Oracle-managed key
- **Cross-region replication:** Off
- **Performance-based auto-tune:** Off
- **Scheduled backups:** Gold

The details page can also show the **volume OCID**, creation date, backup schedule and any backup/replication warnings. A warning that the new volume has not yet been backed up does not mean that volume creation failed.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-15-created-block-volume-information-and-settings.png" alt="Figure 15: Created Block Volume — Information and settings" width="850">
</p>

<p align="center"><em>Figure 15 — Created Block Volume — Information and settings</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-16-gold-backup-policy-scheduled-backups-and-upcoming-dates.png" alt="Figure 16: Gold backup policy — Scheduled backups and upcoming dates" width="850">
</p>

<p align="center"><em>Figure 16 — Gold backup policy — Scheduled backups and upcoming dates</em></p>

---

## Part B — Attach the Block Volume to the Compute Instance

**Step 1 — Open Attached instances.** From the Block Volume details page, select **Attached instances** and click **Attach to instance**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-17-open-attached-instances-and-choose-attach-to-instance.png" alt="Figure 17: Open Attached instances and choose Attach to instance" width="850">
</p>

<p align="center"><em>Figure 17 — Open Attached instances and choose Attach to instance</em></p>

**Step 2 — Choose iSCSI attachment.** Under **Attachment type**, OCI provides two options:

- **iSCSI:** It is compatible with **all operating systems except Windows**. It uses the iSCSI protocol to connect the Block Volume to a server. The connection is established in Linux by executing the **iSCSI commands provided by OCI**.
- **Paravirtualized:** It **supports Oracle Linux only**. This restricts its flexibility when the Block Volume needs to be attached to another server using a different operating system.

**Select iSCSI for this lab.** It is preferred in this procedure because it provides flexibility when detaching the Block Volume from one server and reattaching it to another server running a different supported operating system. The iSCSI connection will be completed through the Linux terminal in the following steps.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-18-select-iscsi-attachment-type.png" alt="Figure 18: Select iSCSI attachment type" width="850">
</p>

<p align="center"><em>Figure 18 — Select iSCSI attachment type</em></p>

**Step 3 — Choose the access type.** OCI offers the following options:

| Access type | Function |
|---|---|
| **Read/Write** | The volume can be read and modified by **one instance**; not shareable. **Chosen for this lab.** |
| **Read/Write — shareable** | Allows multiple instances to attach with read/write access. Shared writes require proper coordination or a clustered file system to prevent corruption. |
| **Read-only — shareable** | Allows attachment to multiple instances for viewing/reading without modifying the volume. |

We normally choose **Read/Write** for a single-server exercise such as this one.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-19-choose-read-write-access-type.png" alt="Figure 19: Choose Read/Write access type" width="850">
</p>

<p align="center"><em>Figure 19 — Choose Read/Write access type</em></p>

**Step 4 — Select the required server.** Under **Instance**, choose **Select instance**, then:

- **Compartment:** `ComputeandStorage`
- **Instance:** `hub_server1`

Review the server details, including its **Oracle Linux 9.8 image** and **VM.Standard.E5.Flex** shape, to ensure that the intended server is selected.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-20-choose-hub-server1-from-the-computeandstorage-compartment.png" alt="Figure 20: Choose hub_server1 from the ComputeandStorage compartment" width="850">
</p>

<p align="center"><em>Figure 20 — Choose hub_server1 from the ComputeandStorage compartment</em></p>

**Step 5 — Click Attach.** Review the selected instance and the settings displayed in the screenshot:

- **Require CHAP credentials:** Off for this exercise
- **Use Oracle Cloud Agent to automatically connect to iSCSI-attached volumes:** Off because the commands are run manually in this exercise
- **Device path:** Available to select if required

Click **Attach**. When OCI displays the confirmation message, close it. The message reminds us that the **iSCSI commands must be executed in the server after Console attachment**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-21-review-settings-and-click-attach.png" alt="Figure 21: Review settings and click Attach" width="850">
</p>

<p align="center"><em>Figure 21 — Review settings and click Attach</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-22-oci-message-run-iscsi-commands-after-attachment.png" alt="Figure 22: OCI message — Run iSCSI commands after attachment" width="850">
</p>

<p align="center"><em>Figure 22 — OCI message — Run iSCSI commands after attachment</em></p>

> **Important:** **Attaching the Block Volume in the OCI Console does not yet make the storage ready for use in Linux.** It must also be **connected, partitioned, configured, formatted and mounted** inside the server.

**Step 6 — Open the instance storage details.** Navigate to **Compute → Instances**, open **`hub_server1`**, select the **Storage** tab and locate the **Attached block volumes** section.

For `server1_bv`, open the **three-dot menu (⋯)** and choose **iSCSI commands & information**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-23-open-the-instance-storage-tab.png" alt="Figure 23: Open the instance Storage tab" width="850">
</p>

<p align="center"><em>Figure 23 — Open the instance Storage tab</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-24-find-the-block-volume-under-attached-block-volumes.png" alt="Figure 24: Find the Block Volume under Attached block volumes" width="850">
</p>

<p align="center"><em>Figure 24 — Find the Block Volume under Attached block volumes</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-25-select-iscsi-commands-and-information.png" alt="Figure 25: Select iSCSI commands and information" width="850">
</p>

<p align="center"><em>Figure 25 — Select iSCSI commands and information</em></p>

**Step 7 — Review iSCSI Commands & Information.** The panel contains two groups:

- **Connect:** Commands used to register and connect the Block Volume to the Linux server.
- **Disconnect:** Commands used to log out and remove the connection when intentionally detaching it.

It also displays the **volume IQN** (iSCSI Qualified Name), **target IP address** and **port**. The lab screenshot uses port **3260**. **Copy the Connect commands for the exact Block Volume from the OCI Console**; the target values can vary between attachments.

> **Warning shown in OCI:** Before detaching the volume, **unmount the file system and run the Disconnect commands**. When adding the volume to `/etc/fstab`, include the **`_netdev`** and **`nofail`** mount options to avoid startup problems when network storage is temporarily unavailable.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-26-iscsi-connect-and-disconnect-commands-and-warnings.png" alt="Figure 26: iSCSI Connect and Disconnect commands and warnings" width="850">
</p>

<p align="center"><em>Figure 26 — iSCSI Connect and Disconnect commands and warnings</em></p>

---

## Part C — Connect and Verify the Block Volume in Linux

**Step 1 — Log in to the server using PuTTY.** Connect to `hub_server1` over SSH with the `opc` account and the private key configured for the instance. Check the currently visible storage:

```bash
lsblk
```

At this stage, the Linux terminal shows the **Boot Volume**, including its partitions and root file system. The new disk may not yet be visible because the manual iSCSI connection has not been completed.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-27-before-connection-lsblk-shows-the-existing-boot-volume.png" alt="Figure 27: Before connection — lsblk shows the existing Boot Volume" width="850">
</p>

<p align="center"><em>Figure 27 — Before connection — lsblk shows the existing Boot Volume</em></p>

**Step 2 — Copy and execute the iSCSI Connect commands.** Return to **iSCSI commands & information**, copy the **Connect** section and execute its commands in PuTTY, in the same order.

The sample shown in your screenshots is:

```bash
sudo iscsiadm -m node -o new -T iqn.2015-12.com.oracleiaas:34f93514-7d6e-4506-a4cf-3d71fca7ba69 -p 169.254.2.2:3260
sudo iscsiadm -m node -o update -T iqn.2015-12.com.oracleiaas:34f93514-7d6e-4506-a4cf-3d71fca7ba69 -n node.startup -v automatic
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:34f93514-7d6e-4506-a4cf-3d71fca7ba69 -p 169.254.2.2:3260 -l
```

The first command **registers the target**, the second **sets automatic iSCSI login**, and the third **logs in to the target**.

**Use the values generated for the active attachment**, not these sample values, when repeating the exercise on another server or volume.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-28-copy-the-oci-generated-iscsi-connect-commands.png" alt="Figure 28: Copy the OCI-generated iSCSI Connect commands" width="850">
</p>

<p align="center"><em>Figure 28 — Copy the OCI-generated iSCSI Connect commands</em></p>

**Step 3 — Verify the new disk.** In PuTTY, run:

```bash
lsblk
```

The screenshot now shows **`sdb` — 50G — disk**, in addition to the existing Boot Volume (`sda`). This verifies that the new Block Volume is detected by Linux.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-29-after-connection-sdb-50g-appears-in-lsblk.png" alt="Figure 29: After connection — sdb 50G appears in lsblk" width="850">
</p>

<p align="center"><em>Figure 29 — After connection — sdb 50G appears in lsblk</em></p>

**Step 4 — Check mounted file systems.** Run:

```bash
df -h
```

This displays currently mounted file systems and their used and available space. The new 50 GB disk is **not yet listed as a mounted file system** because no partition, LVM file system or mount directory has been configured for it.

**Difference:** `lsblk` shows disks and partitions, whereas `df -h` shows mounted file systems and their available space.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-30-df-h-new-disk-is-not-mounted-yet.png" alt="Figure 30: df -h — New disk is not mounted yet" width="850">
</p>

<p align="center"><em>Figure 30 — df -h — New disk is not mounted yet</em></p>

---

## Part D — Partition, Configure LVM and Mount the Disk

> **Before continuing:** These commands must be used on the **new, empty 50 GB disk** identified as `/dev/sdb` in this lab. Verify this with `lsblk`. Using `fdisk`, `pvcreate` or `mkfs.ext4` on a disk that already contains data may result in data loss. **Do not perform these steps on the Boot Volume (`/dev/sda`).**

**Step 1 — Switch to the root user.** Administrative access is needed to manage disks and LVM:

```bash
sudo su - root
```

**Step 2 — Open the partitioning tool.** Enter:

```bash
fdisk /dev/sdb
```

Here, `/dev/sdb` is the newly attached **50 GB Block Volume**. In `fdisk`, enter **`m`** to display the help menu and available commands.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-31-fdisk-dev-sdb-open-help-using-m.png" alt="Figure 31: fdisk /dev/sdb — Open help using m" width="850">
</p>

<p align="center"><em>Figure 31 — fdisk /dev/sdb — Open help using m</em></p>

**Step 3 — Create a new partition.** Inside `fdisk`:

1. Enter **`n`** to create a new partition.
2. Select **`p`** for a **primary partition** in this lab's partitioning screen.
3. Choose **partition number `1`**.
4. Accept the default **first sector** and **last sector** by pressing Enter, allocating nearly all available space.
5. Enter **`w`** to **write the partition table and exit**.

The first partition is named **`/dev/sdb1`**. The number `1` identifies the **first partition on this disk**, rather than the first Block Volume connected to the server.

We choose one partition for this lab to use the available volume capacity without splitting it into several smaller partitions.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-32-fdisk-enter-n-to-create-a-new-partition.png" alt="Figure 32: fdisk — Enter n to create a new partition" width="850">
</p>

<p align="center"><em>Figure 32 — fdisk — Enter n to create a new partition</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-33-fdisk-select-p-and-accept-the-partition-defaults.png" alt="Figure 33: fdisk — Select p and accept the partition defaults" width="850">
</p>

<p align="center"><em>Figure 33 — fdisk — Select p and accept the partition defaults</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-34-fdisk-write-changes-with-w.png" alt="Figure 34: fdisk — Write changes with w" width="850">
</p>

<p align="center"><em>Figure 34 — fdisk — Write changes with w</em></p>

**Step 4 — Create the Physical Volume (PV).** Run:

```bash
pvcreate /dev/sdb1
```

A **Physical Volume** is a storage unit prepared on a disk or disk partition. It provides space that LVM can manage for storing application data after the file system is configured. This command initializes `/dev/sdb1` as the Physical Volume; successful output confirms its creation.

**Command correction:** `pvcreate/dev/sdb1` fails because there is no space between the command and device path. Use **`pvcreate /dev/sdb1`**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-35-pvcreate-physical-volume-successfully-created.png" alt="Figure 35: pvcreate — Physical Volume successfully created" width="850">
</p>

<p align="center"><em>Figure 35 — pvcreate — Physical Volume successfully created</em></p>

**Step 5 — Display the Physical Volume details.** Run:

```bash
pvdisplay /dev/sdb1
```

The screenshot identifies **PV Name `/dev/sdb1`** and **PV Size `<50.00 GiB`**. Initially the **VG Name** is blank because a Volume Group has not yet been created.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-36-pvdisplay-check-the-new-pv-size.png" alt="Figure 36: pvdisplay — Check the new PV size" width="850">
</p>

<p align="center"><em>Figure 36 — pvdisplay — Check the new PV size</em></p>

**Step 6 — Create the Volume Group (VG).** Run:

```bash
vgcreate vg_u01 /dev/sdb1
```

A **Volume Group** is a combined pool of storage made from one or more Physical Volumes. When several Block Volumes are attached, their Physical Volumes can be managed together in a group rather than maintaining separate storage spaces for the same application. In this lab, **`vg_u01`** contains one Physical Volume: `/dev/sdb1`.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-37-vgcreate-create-vg-u01.png" alt="Figure 37: vgcreate — Create vg_u01" width="850">
</p>

<p align="center"><em>Figure 37 — vgcreate — Create vg_u01</em></p>

**Step 7 — Display the Volume Group details.** Run:

```bash
vgdisplay vg_u01
```

The screenshot shows:

| Property | Value |
|---|---|
| **VG Name** | `vg_u01` |
| **VG Size** | `<50.00 GiB` |
| **PE Size** | `4.00 MiB` |
| **Total PE** | `12799` |
| **Free PE** | `12799` (before creating the LV) |

**PE stands for Physical Extent.** An extent is a unit of storage space allocated by LVM, **not a bit**. In this example, the VG contains **12,799 extents, each 4 MiB**, and all extents are initially free. This is the value used in the next step.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-38-vgdisplay-vg-capacity-and-number-of-extents.png" alt="Figure 38: vgdisplay — VG capacity and number of extents" width="850">
</p>

<p align="center"><em>Figure 38 — vgdisplay — VG capacity and number of extents</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-39-vgdisplay-total-pe-12799-highlighted.png" alt="Figure 39: vgdisplay — Total PE 12799 highlighted" width="850">
</p>

<p align="center"><em>Figure 39 — vgdisplay — Total PE 12799 highlighted</em></p>

**Step 8 — Create the Logical Volume (LV).** Run:

```bash
lvcreate -l 12799 -n lv_u01 vg_u01
```

A **Logical Volume** is a logical partition or storage area created from a Volume Group. It can be resized or moved according to storage requirements. Here, the command creates **`lv_u01`** inside **`vg_u01`** and allocates the **12,799 available extents** displayed by `vgdisplay`. A file system will be created on this Logical Volume to store the application files and data.

- **`-l 12799`** — number of extents to allocate.
- **`-n lv_u01`** — name of the new Logical Volume.
- **`vg_u01`** — Volume Group from which the space is allocated.

The number **12799 is specific to this lab**; check `vgdisplay` before using an extent count on a different volume. Logical Volumes can later be resized through LVM and file-system operations when required.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-40-lvcreate-create-lv-u01.png" alt="Figure 40: lvcreate — Create lv_u01" width="850">
</p>

<p align="center"><em>Figure 40 — lvcreate — Create lv_u01</em></p>

Check the storage hierarchy again:

```bash
lsblk
```

The expected structure is:

```text
sdb               50G  disk
└─sdb1            50G  part
  └─vg_u01-lv_u01 50G  lvm
```

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-41-lsblk-confirm-sdb-sdb1-and-the-logical-volume.png" alt="Figure 41: lsblk — Confirm sdb, sdb1 and the Logical Volume" width="850">
</p>

<p align="center"><em>Figure 41 — lsblk — Confirm sdb, sdb1 and the Logical Volume</em></p>

**Step 9 — Verify the Logical Volume path.** Run:

```bash
ls -l /dev/mapper/vg_u01-lv_u01
```

This confirms that the Linux **device-mapper path** exists for the Logical Volume. The screenshot shows that the LVM device path points to a device such as `../dm-2`. This is the path used for formatting and mounting.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-42-ls-l-verify-the-lv-device-mapper-path.png" alt="Figure 42: ls -l — Verify the LV device-mapper path" width="850">
</p>

<p align="center"><em>Figure 42 — ls -l — Verify the LV device-mapper path</em></p>

**Step 10 — Format the Logical Volume with ext4.** Run:

```bash
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```

This creates the **ext4 file system** on the Logical Volume. Linux can now organize files and directories in that storage space.

> **Important:** **Formatting is done only for a new, empty Logical Volume in this exercise.** Running `mkfs.ext4` again on a volume containing data may destroy that data. When reattaching an existing volume to a replacement server, use its existing file system rather than formatting it again.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-43-mkfs-ext4-create-the-ext4-file-system-corrected.png" alt="Figure 43: mkfs.ext4 — Create the ext4 file system" width="850">
</p>

<p align="center"><em>Figure 43 — mkfs.ext4 — Create the ext4 file system</em></p>

**Step 11 — Create a mount directory.** Run:

```bash
mkdir /u01
```

The directory **`/u01`** is created under the **root `/` directory**. It acts as the location where files stored on the attached Block Volume can be accessed.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-44-mkdir-create-u01.png" alt="Figure 44: mkdir — Create /u01" width="850">
</p>

<p align="center"><em>Figure 44 — mkdir — Create /u01</em></p>

**Step 12 — Mount the Logical Volume.** Run:

```bash
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

This attaches the ext4 file system on `lv_u01` to the directory `/u01`. Files written to **`/u01`** are now stored on the Block Volume.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-45-mount-attach-the-lv-to-u01-corrected.png" alt="Figure 45: mount — Attach the LV to /u01" width="850">
</p>

<p align="center"><em>Figure 45 — mount — Attach the LV to /u01</em></p>

Verify the mount using:

```bash
lsblk
```

The `MOUNTPOINTS` column should now show **`/u01`** for the Logical Volume `vg_u01-lv_u01`.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-46-lsblk-confirm-the-logical-volume-is-mounted-on-u01.png" alt="Figure 46: lsblk — Confirm the Logical Volume is mounted on /u01" width="850">
</p>

<p align="center"><em>Figure 46 — lsblk — Confirm the Logical Volume is mounted on /u01</em></p>

**Step 13 — Configure the mount to persist after reboot.** The manual `mount` command enables access for the current session. To automatically mount the file system after the instance starts again, edit the Linux file-system configuration file **`/etc/fstab`**:

```bash
vi /etc/fstab
```

Add the following line at the end of the file, **without deleting the existing entries**:

```fstab
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail  0  2
```

**What the entry means:**

| Value | Explanation |
|---|---|
| `/dev/mapper/vg_u01-lv_u01` | Logical Volume to mount |
| `/u01` | Directory where it will be mounted |
| `ext4` | File-system type |
| `defaults` | Normal default mount settings |
| `_netdev` | Identifies the storage as network-dependent, important for an iSCSI volume |
| `nofail` | Allows the system to continue startup if this additional volume is unavailable |
| `0` | Disable the `dump` backup flag |
| `2` | File-system check order for this non-root file system |

The `_netdev` option is **spelled with an underscore**. OCI's warning specifically requests `_netdev` and `nofail` for this iSCSI setup.

**For the `vi` editor:** Press `i` to insert the entry, press `Esc`, then enter `:wq` and press Enter to save and exit.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-47-open-the-etc-fstab-file.png" alt="Figure 47: Open the /etc/fstab file" width="850">
</p>

<p align="center"><em>Figure 47 — Open the /etc/fstab file</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-48-add-the-u01-mount-line-with-netdev-and-nofail.png" alt="Figure 48: Add the /u01 mount line with _netdev and nofail" width="850">
</p>

<p align="center"><em>Figure 48 — Add the /u01 mount line with _netdev and nofail</em></p>

**Step 14 — Apply the fstab entry.** Run:

```bash
mount -a
```

This applies eligible mounts configured in `/etc/fstab`. The command often produces no output when it succeeds. Use the next verification step to confirm that the volume is mounted correctly.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-49-mount-a-apply-the-saved-mount-configuration-corrected.png" alt="Figure 49: mount -a — Apply the saved mount configuration" width="850">
</p>

<p align="center"><em>Figure 49 — mount -a — Apply the saved mount configuration</em></p>

**Step 15 — Verify the final disk and file-system details.** Run:

```bash
lsblk
df -h
```

The completed setup shows **`sdb → sdb1 → vg_u01-lv_u01 → /u01`**. In the screenshot, `df -h` shows the `/u01` file system as approximately **49G** in size, with around **47G available**. Usable capacity is slightly lower than the nominal volume size because of the file system and storage metadata.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-50-final-verification-lsblk-and-df-h-confirm-u01.png" alt="Figure 50: Final verification — lsblk and df -h confirm /u01" width="850">
</p>

<p align="center"><em>Figure 50 — Final verification — lsblk and df -h confirm /u01</em></p>

**Step 16 — Reboot the instance.** From **Compute → Instances**, select `hub_server1`, open the instance action menu and choose **Reboot**.

After the instance restarts, reconnect through PuTTY and repeat:

```bash
lsblk
df -h
```

Confirm that **`/u01`** is still present. This verifies the persistent mount configuration.

> **Practical note:** Keep the terminal session open while carrying out and checking the configuration, so you can correct errors if necessary. A real reboot disconnects SSH; reconnect after the instance comes back online.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-bv-51-oci-compute-instance-reboot-to-confirm-the-persistent-mount.png" alt="Figure 51: OCI Compute instance — Reboot to confirm the persistent mount" width="850">
</p>

<p align="center"><em>Figure 51 — OCI Compute instance — Reboot to confirm the persistent mount</em></p>

---

## Linux Command Reference

The commands below follow this lab and briefly explain their purpose. The list includes `sudo su - root` and `lsblk`.

| Command | Purpose |
|---|---|
| `sudo su - root` | Switch from the standard user to the root login shell to perform administrative storage tasks. |
| `lsblk` | Display block devices, disks, partitions, Logical Volumes and mount points. |
| `df -h` | Show mounted file-system capacity, used space and available space in human-readable units. |
| `fdisk /dev/sdb` | Open the partitioning utility for the new disk. |
| `m` *(inside fdisk)* | Display the `fdisk` help menu. |
| `n` *(inside fdisk)* | Add a new partition. |
| `p` *(partition-type prompt)* | Select a primary partition in this lab; `p` at the main menu can also print partition details. |
| `1` *(partition prompt)* | Select the first partition number. |
| `w` *(inside fdisk)* | Save the partition table and exit `fdisk`. |
| `pvcreate /dev/sdb1` | Initialize partition `/dev/sdb1` as an LVM Physical Volume. |
| `pvdisplay /dev/sdb1` | Display details of the Physical Volume. |
| `vgcreate vg_u01 /dev/sdb1` | Create the Volume Group `vg_u01` from the Physical Volume. |
| `vgdisplay vg_u01` | Display Volume Group details including VG size, PE size and available extents. |
| `lvcreate -l 12799 -n lv_u01 vg_u01` | Create Logical Volume `lv_u01`, allocating 12799 extents from `vg_u01`. |
| `ls -l /dev/mapper/vg_u01-lv_u01` | Check the LVM device-mapper path. |
| `mkfs.ext4 /dev/mapper/vg_u01-lv_u01` | Create an ext4 file system on the new Logical Volume. **Destructive if data already exists.** |
| `mkdir /u01` | Create the mount directory `/u01`. |
| `mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01` | Mount the ext4 Logical Volume at `/u01`. |
| `vi /etc/fstab` | Edit the file-system table to configure persistent mounting. |
| `mount -a` | Mount file systems configured in `/etc/fstab` that are eligible for mounting. |
| `ls -lrt` | List directory contents in long format, sorted by modification time (shown in an additional terminal screenshot). |
| `sudo iscsiadm -m node -o new...` | Add/register the iSCSI target details on the Linux server. |
| `sudo iscsiadm -m node -o update...` | Configure automatic startup for the registered iSCSI target. |
| `sudo iscsiadm -m node... -l` | Log in to the iSCSI target and connect the volume. |
| `sudo iscsiadm -m node... -u` | Log out of the iSCSI target when disconnecting. |
| `sudo iscsiadm -m node -o delete...` | Remove the iSCSI target record when intentionally disconnecting the volume. |

**iSCSI Disconnect commands (reference only)**

The **Disconnect** commands are provided separately in the OCI panel. These should be used only when the volume is being safely disconnected and detached, **after unmounting the file system**. The example displayed in this lab is:

```bash
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:34f93514-7d6e-4506-a4cf-3d71fca7ba69 -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:34f93514-7d6e-4506-a4cf-3d71fca7ba69 -p 169.254.2.2:3260
```

**Commands in execution order (Linux storage configuration)**

```bash
# Check the new Block Volume after iSCSI connection
lsblk
df -h

# Switch to root
sudo su - root

# Partition the new, empty Block Volume
fdisk /dev/sdb
# Inside fdisk: m → n → p → 1 → Enter → Enter → w

# Physical Volume
pvcreate /dev/sdb1
pvdisplay /dev/sdb1

# Volume Group
vgcreate vg_u01 /dev/sdb1
vgdisplay vg_u01

# Logical Volume (12799 extents from this lab)
lvcreate -l 12799 -n lv_u01 vg_u01
lsblk
ls -l /dev/mapper/vg_u01-lv_u01

# Format and mount
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
mkdir /u01
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01

# Configure persistent mounting
vi /etc/fstab
# Add: /dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
mount -a

# Verify
lsblk
df -h
```

---

## Basic Lab Workflow

```text
Create a Block Volume in the OCI Console
                  ↓
Attach the Block Volume to the server (iSCSI)
                  ↓
Connect the Block Volume inside Linux
                  ↓
Create the partition (sdb1)
                  ↓
Create a Physical Volume (PV)
                  ↓
Create a Volume Group (VG)
                  ↓
Create a Logical Volume (LV)
                  ↓
Format the LV with ext4
                  ↓
Create /u01 and mount the Logical Volume
                  ↓
Update /etc/fstab → mount -a → Verify → Reboot
```

**Result:** The **50 GB** Block Volume `server1_bv` is attached to **`hub_server1`**, prepared with LVM, formatted as **ext4** and accessible from **`/u01`**. The configured mount is checked again after the server reboots.
