# OCI Block Volume Resizing — Console and Linux (PuTTY)

This lab demonstrates increasing an **attached block volume from 50 GB to 60 GB** in Oracle Cloud Infrastructure (OCI), followed by expanding the disk partition, LVM physical volume, logical volume and filesystem inside Linux.

**Screenshot order:** Screenshots 01–28 follow the original sequence. The original **Resizing 31** (`resize2fs`) is presented as screenshot **29**, followed by the original **Resizing 30** (final `df -h`) as screenshot **30**. The original Resizing 29 was a duplicate `resize2fs` screenshot and is omitted. This corrects the ordering without changing the operations.

**Two stages:** **A. OCI Console** (increase the provisioned volume capacity) and **B. Linux through PuTTY** (make that capacity usable on `/u01`).

| Item | Value |
|---|---|
| Region | US East (Ashburn) |
| Compartment | `ComputeandStorage` |
| Instance | `hub_server1` |
| Block volume | `server1_bv` |
| Existing → target volume | `50 GB` → `60 GB` |
| Disk / partition | `/dev/sdb` / `/dev/sdb1` |
| Volume group / logical volume | `vg_u01` / `lv_u01` |
| Logical volume path | `/dev/mapper/vg_u01-lv_u01` |
| Mount point | `/u01` |

**Before starting:** Back up important data, verify the correct instance and attached volume, and check the disk-to-mount mapping. Use a change window and ensure there is no concurrent storage maintenance. **The disk names and LVM paths in this tutorial are examples specific to this instance; do not run resizing commands against another disk without verifying its identity.** The instance and block volume shown are in the `ComputeandStorage` compartment and in the same availability domain. This example is an **online expansion**, not a detached-volume procedure.

**Storage sequence:** `OCI volume → /dev/sdb → /dev/sdb1 → PV → VG → LV → filesystem → /u01`.

## A. Resizing in the OCI Console


**Step 1 — Open the instance**

On the OCI home page, open **Resources → My recently viewed** and select `hub_server1`. Its initial state is **Stopped**.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-01.png" alt="OCI Console Step 1: Open the instance" width="900"></p>


**Step 2 — Start the instance**

On the **Instance details** page, select **Start**.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-02.png" alt="OCI Console Step 2: Start the instance" width="900"></p>


**Step 3 — Confirm Running**

Navigate to **Compute → Instances**, choose compartment `ComputeandStorage`, and confirm that `hub_server1` shows **Running**.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-03.png" alt="OCI Console Step 3: Confirm Running" width="900"></p>


**Step 4 — Open Block Volumes**

Go to **Storage → Block Storage → Block Volumes**. Keep the `ComputeandStorage` compartment selected.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-04.png" alt="OCI Console Step 4: Open Block Volumes" width="900"></p>


**Step 5 — Select the block volume**

Find `server1_bv` and confirm that its state is **Available**. Open its details page. Verify the size is **50 GB** and check the attachment to the intended instance.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-05.png" alt="OCI Console Step 5: Select the block volume" width="900"></p>


**Note:** In the OCI console, **Available** is a volume lifecycle state; it does not by itself prove the volume is attached. Verify the attachment separately under **Attached instances**. An older, terminated volume may also be visible in the list—do not select it.


**Step 6 — Select Edit**

On the `server1_bv` details page, click **Edit**.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-06.png" alt="OCI Console Step 6: Select Edit" width="900"></p>


**Step 7 — Find the size setting**

Under **Volume size and performance**, locate **Volume size (in GB)**. The existing size is 50 GB.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-07.png" alt="OCI Console Step 7: Find the size setting" width="900"></p>


**Step 8 — Enter the new size**

Change **Volume size (in GB)** to **60**. Keep other settings unchanged for this lab.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-08.png" alt="OCI Console Step 8: Enter the new size" width="900"></p>


**Step 9 — Save the change**

Select **Update** and let OCI provision the revised capacity. The existing volume is being expanded; there is no need to create another block volume.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-09.png" alt="OCI Console Step 9: Save the change" width="900"></p>


**Step 10 — Review the Linux rescan instructions**

OCI displays a **Resize block volume** dialog. Review or copy the rescan commands; the Linux stage below uses the verified device path `/dev/sdb` from this instance.


<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-10.png" alt="OCI Console: rescan instructions" width="900"></p>


The block volume has been resized in the OCI Console. Next, use PuTTY to rescan the disk and resize the Linux partition, physical volume, logical volume, and filesystem, following the steps below. **There is no operating system change.**

## B. Resizing in Linux through PuTTY

Connect to `hub_server1` with PuTTY as `opc`. The commands and device paths below match this lab. Each step explains **what to do, why it is needed, and what to confirm** before proceeding.

**Storage path in this lab:** `/dev/sdb` → `/dev/sdb1` → PV `/dev/sdb1` → VG `vg_u01` → LV `lv_u01` → filesystem `/u01`.

**Before modifying storage:** Confirm that `/dev/sdb` is the intended attached disk, protect important data, and avoid making changes to unrelated disks.

**Step 1 — Copy the rescan commands from OCI**

After increasing the block volume size in the OCI Console, the **Resize block volume** window displays two rescan commands. Copy both commands. They contain an OCI device-path placeholder, so **do not execute them yet**. The verified disk path will be substituted in Step 5.

**First OCI command:**
```bash
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
```

**Second OCI command:**
```bash
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```

These commands are intended to help Linux recognize the additional block volume capacity. The first reads the device; the second requests a device rescan.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-10.png" alt="PuTTY Step 1: generic OCI rescan commands" width="900"></p>

---

**Step 2 — Switch to the root account**

Connect to `hub_server1` through PuTTY and sign in with the `opc` user. Switch to the administrator (root) account so storage-management commands can be executed.

```bash
sudo su - root
```

A prompt similar to `[root@hub-server1 ~]#` confirms root access. This changes the user privileges in the Linux terminal; **the operating system itself is not being changed**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-11.png" alt="PuTTY Step 2: Switch to the root account" width="900"></p>

---

**Step 3 — Check the existing disk and volume sizes**

Run:

```bash
lsblk
```

This command lists disks, partitions, logical volumes, and their mount points. In the screenshot, **`sdb` is 60G**, but **`sdb1` is 50G** and **`vg_u01-lv_u01` remains 50G**, mounted at `/u01`.

This difference is expected at this stage: OCI has increased the disk capacity, but the partition and logical volume have not yet been extended.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-12.png" alt="PuTTY Step 3: Check the disk and its partitions" width="900"></p>

---

**Step 4 — Identify the specific disk**

On a server with multiple block volumes, it is important to identify the exact disk that needs resizing. For this lab, inspect `/dev/sdb` with:

```bash
lsblk -ap /dev/sdb | head -2
```

`lsblk -ap` displays the device using its complete path, while `head -2` limits the result to the first two lines. The output identifies **`/dev/sdb` as the target 60G disk**. Before any change, also confirm its partition and LVM mapping from `lsblk`; other servers may use a different disk path.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-13.png" alt="PuTTY Step 4: Confirm the target device" width="900"></p>

---

**Step 5 — Modify both rescan commands for `/dev/sdb`**

The original OCI commands contain `/dev/oracleoci/oraclevd<paste device suffix here>`. Since the Linux device identified in this lab is **`/dev/sdb`**, substitute that device path before running the commands.

**First command — original:**
```bash
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
```
**First command — modified for this lab:**
```bash
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```

**Second command — original:**
```bash
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```
**Second command — modified for this lab:**
```bash
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```

The replacement is **specific to this instance**. If the disk appears under another name, use the verified device rather than copying `/dev/sdb` blindly. Neither command expands the partition or logical volume; those are separate operations below.

---

**Step 6 — Execute the two modified rescan commands**

Run the two commands in PuTTY one after another.

**a) First rescan command:**
```bash
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```

The screenshot shows `1+0 records in`, `1+0 records out`, and `512 bytes copied`. The command reads one block from `/dev/sdb` and sends the result to `/dev/null`; it does **not** overwrite data on the disk.

**b) Second rescan command:**
```bash
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```

The output `1` confirms that the rescan request was sent through the Linux device interface. Now check the device sizes again rather than assuming that all storage layers have expanded.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-14.png" alt="PuTTY Step 6: Apply both modified rescan commands in PuTTY" width="900"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-15.png" alt="PuTTY Step 6: Apply both modified rescan commands in PuTTY" width="900"></p>

---

**Step 7 — Verify the disk size after the rescan**

Run:
```bash
lsblk
```

The screenshot confirms **`sdb` = 60G**. However, **`sdb1` = 50G** and **`vg_u01-lv_u01` = 50G**. This shows that the disk size is recognized, but the partition and logical volume are still at the previous size. The next task is to expand the partition.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-16.png" alt="PuTTY Step 7: Verify the new disk size" width="900"></p>

---

**Step 8 — Check whether the disk partition exists**

Run:
```bash
sudo parted /dev/sdb print
```

This displays the partition table for `/dev/sdb`. The screenshot shows **partition 1** beginning at approximately `1049kB` and ending at `53.7GB`, while the complete disk is shown as `64.4GB`. The output confirms that a partition exists but does not yet occupy the enlarged disk. (`parted` uses decimal units, so its displayed values differ from the `60G` shown by `lsblk`.)

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-17.png" alt="PuTTY Step 8: Examine the partition table" width="900"></p>

---

**Step 9 — Increase partition 1 to the new disk size**

Run:
```bash
sudo growpart /dev/sdb 1
```

Here `/dev/sdb` is the disk, and `1` means the first partition, **`/dev/sdb1`**. `growpart` extends that partition into the additional unallocated disk space without changing its starting point. The screenshot displays **`CHANGED: partition=1`**, indicating that the partition was enlarged. This step does not yet extend the logical volume or filesystem.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-18.png" alt="PuTTY Step 9: Grow partition 1" width="900"></p>

---

**Step 10 — Check the partition growth again**

Run the same command once more, as shown in the original lab:
```bash
sudo growpart /dev/sdb 1
```

The screenshot returns **`NOCHANGE: partition 1 ... it cannot be grown`**. In this lab, that is expected because the first execution already extended the partition as far as possible. It does not mean the previous resizing failed. The next step verifies the result using `parted`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-19.png" alt="PuTTY Step 10: Check if further growth remains" width="900"></p>

---

**Step 11 — Verify the expanded partition using `parted`**

Run:
```bash
sudo parted /dev/sdb print
```

This time, **partition 1 reaches approximately `64.4GB`**, matching the full disk capacity displayed by `parted`. This confirms that the partition has been enlarged successfully. The LVM allocation is still a separate step.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-20.png" alt="PuTTY Step 11: Confirm the expanded partition" width="900"></p>

---

**Step 12 — Verify the disk, partition, and logical volume using `lsblk`**

Run:
```bash
lsblk
```

Compare these three values in the attached screenshot:

- **Disk `/dev/sdb`: 60G** — enlarged.
- **Partition `/dev/sdb1`: 60G** — enlarged.
- **Logical volume `vg_u01-lv_u01`: 50G** — still the old size, mounted at `/u01`.

This is the exact point where partition resizing is complete and LVM resizing must begin.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-21.png" alt="PuTTY Step 12: Verify disk and partition sizes with `lsblk`" width="900"></p>

---

**Step 13 — Inspect the logical volume before resizing**

Run:
```bash
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```

This displays detailed information about logical volume **`lv_u01`** within volume group **`vg_u01`**, including its path, size, and physical-volume mapping. The screenshot highlights **`LV Size <50.00 GiB`** and identifies **`/dev/sdb1`** as the underlying physical volume. The logical volume has not increased even though the partition is now 60G.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-22.png" alt="PuTTY Step 13: Inspect the current logical volume" width="900"></p>

---

**Step 14 — Resize the Physical Volume**

Run:
```bash
pvresize /dev/sdb1
```

A **Physical Volume (PV)** is the disk or partition used by Linux Logical Volume Manager (LVM). Here, `/dev/sdb1` is the PV associated with `vg_u01`. `pvresize` makes LVM recognize the additional capacity of the expanded partition. The screenshot reports **`1 physical volume(s) resized or updated`**. This creates free space within the volume group; it does not automatically increase `lv_u01`.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-23.png" alt="PuTTY Step 14: Resize the Physical Volume" width="900"></p>

---

**Step 15 — Verify the Physical Volume after resizing**

Run:
```bash
pvdisplay /dev/sdb1
```

The screenshot shows **`PV Size <60.00 GiB`**, **`Allocated PE 12799`**, and **`Free PE 2560`**. An **extent (PE)** is a unit of storage allocation in LVM; here each PE is 4 MiB. The allocated extents still correspond to roughly 50 GiB, while the new free extents correspond to **10 GiB**. This is why the PV is larger but the logical volume has not yet increased.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-24.png" alt="PuTTY Step 15: Verify the Physical Volume" width="900"></p>

---

**Step 16 — Check free space in the Volume Group**

Run:
```bash
vgdisplay vg_u01
```

A **Volume Group (VG)** is the storage pool from which LVM logical volumes receive their space. The screenshot displays **`VG Size <60.00 GiB`**, **`Alloc PE / Size 12799 / <50.00 GiB`**, and **`Free PE / Size 2560 / 10.00 GiB`**. Therefore, the volume group recognizes the new 60G capacity, but **10G remains free and has not yet been assigned to the logical volume**. The next step allocates this available space.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-25.png" alt="PuTTY Step 16: Check the Volume Group" width="900"></p>

---

**Step 17 — Extend the Logical Volume**

Run:
```bash
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

A **Logical Volume (LV)** is the usable logical block device created from a volume group. In the command, `-l +100%FREE` means **use all currently unallocated extents in `vg_u01`** for `lv_u01`. The screenshot confirms that the LV changes from **less than 50 GiB to less than 60 GiB**, followed by **`successfully resized`**. This resizes the logical volume, but the filesystem may still report its old usable size. Do not use `+100%FREE` when free space needs to be reserved for other LVs.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-26.png" alt="PuTTY Step 17: Extend the Logical Volume" width="900"></p>

---

**Step 18 — Confirm the logical volume is now 60G**

Run:
```bash
lsblk
```

The screenshot now shows **`sdb` = 60G**, **`sdb1` = 60G**, and **`vg_u01-lv_u01` = 60G**, with `/u01` as its mount point. The disk, partition, and logical-volume layers are all extended. However, `lsblk` reports device sizes; it does not by itself confirm the filesystem's usable capacity.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-27.png" alt="PuTTY Step 18: Verify the logical volume" width="900"></p>

---

**Step 19 — Check the filesystem size before extending it**

Run:
```bash
df -h
```

The screenshot still displays **`49G` for `/u01`**, even though `lsblk` showed a 60G logical volume. This difference is important: `df -h` reports **filesystem capacity**, while `lsblk` reports **block-device capacity**. The logical volume has been extended but the filesystem has not yet been resized. The next step makes that additional capacity usable.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-28.png" alt="PuTTY Step 19: Check filesystem capacity" width="900"></p>

---

**Step 20 — Resize the filesystem**

In this lab, run:
```bash
resize2fs /dev/mapper/vg_u01-lv_u01
```

This expands the **ext-family filesystem** on `lv_u01` to use the newly enlarged logical volume. The screenshot confirms the filesystem is mounted at `/u01`, performs **online resizing**, and displays its new block count. This is the step that makes the extra space available for files and directories.

**Important for repeating the lab:** Verify filesystem type with `df -T /u01` before executing this step. `resize2fs` works with ext2/ext3/ext4, **not XFS**. If the filesystem is XFS, use `sudo xfs_growfs /u01` instead.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-29.png" alt="PuTTY Step 20: Extend the filesystem" width="900"></p>

---

**Step 21 — Verify the final filesystem capacity**

Finally, run:
```bash
df -h
```

The screenshot now shows **`59G` for `/u01`**, instead of the previous **`49G`**. This confirms the additional capacity is now reflected in the filesystem. It can display slightly less than the 60G block device due to filesystem overhead and reserved space. The lab is complete: the disk, partition, PV, VG, LV, and filesystem have been expanded to use the increased block volume capacity.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-resize-30.png" alt="PuTTY Step 21: Confirm the final usable capacity" width="900"></p>

---

**Result:** The volume provisioned in OCI has increased from 50 GB to 60 GB. Its Linux partition, LVM layers, and filesystem at `/u01` now reflect the additional capacity.

## Command Reference — Quick Repeat Procedure

**Always identify the device, partition, LV and filesystem on the target server before executing these commands.** The following sequence matches this lab, with the verification commands included at appropriate points.

```bash
# 1. Become root
sudo su - root

# 2. Inspect the device and filesystem
lsblk
lsblk -f
df -T /u01
lsblk -ap /dev/sdb | head -2

# 3. Refresh disk capacity after the OCI console resize
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
lsblk

# 4. Check and grow partition 1
sudo parted /dev/sdb print
sudo growpart /dev/sdb 1
sudo parted /dev/sdb print
lsblk

# 5. Inspect LVM and resize the physical volume
lvdisplay -am /dev/mapper/vg_u01-lv_u01
pvresize /dev/sdb1
pvdisplay /dev/sdb1
vgdisplay vg_u01

# 6. Grow the LV using available space in vg_u01
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
lsblk

# 7. Verify before filesystem resize
df -h

# 8. For ext2/ext3/ext4 only (the filesystem type used by this lab)
resize2fs /dev/mapper/vg_u01-lv_u01

# 9. Confirm result
df -h
```

**If the filesystem is XFS**, replace the `resize2fs` line with:

```bash
sudo xfs_growfs /u01
```

**Important distinctions:**

| Layer | Meaning | Command or check |
|---|---|---|
| Block volume / disk | Allocated OCI storage and its Linux disk device | Console Edit; `lsblk` |
| Partition | Portion of a disk holding the PV | `growpart`; `parted` |
| Physical Volume (PV) | Disk or partition initialized for LVM | `pvresize`; `pvdisplay` |
| Volume Group (VG) | Storage pool combining one or more PVs | `vgdisplay` |
| Logical Volume (LV) | Virtual block device allocated from a VG | `lvextend`; `lvdisplay` |
| Filesystem | File and directory structure formatted on the LV | `resize2fs` for ext, `xfs_growfs` for XFS; `df -h` |

**Troubleshooting reminders:**

- If the OCI volume is larger but `lsblk` still shows the old disk size, repeat the device-identification and rescan checks; confirm the correct attachment and that OCI provisioning has completed.
- If the disk is larger but the partition is not, check `parted` and run `growpart` against the correct partition number.
- If the PV/VG capacity is larger but the LV is not, check `vgdisplay` for free extents and verify the LV path before `lvextend`.
- If `lsblk` shows a 60G LV but `df -h` still shows 49G, check the filesystem type and perform the appropriate filesystem growth operation.
- If `growpart` returns `NOCHANGE` after a successful expansion, review the partition size before attempting further changes.
- Do not confuse `50 GB` / `60 GB` values in the OCI Console with `GiB`-based numbers or the filesystem's usable size. Small differences are expected.

