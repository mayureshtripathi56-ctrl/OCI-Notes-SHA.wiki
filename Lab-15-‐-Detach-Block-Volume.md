# Detaching a Block Volume in Oracle Cloud Infrastructure (OCI)

## Overview

Detaching a Block Volume is the reverse process of attaching a Block Volume to a Compute Instance.

Before detaching a Block Volume, the mounted filesystem must be unmounted, the iSCSI connection must be disconnected, and the corresponding entry in the `/etc/fstab` file must be removed if it was added during mounting.

This procedure demonstrates how to safely detach the **60 GB Block Volume (server1_bv)** from the OCI Compute Instance **hub-server1** using PuTTY and the OCI Console.

**Important:** Ensure that all required data has been saved and that no applications are actively using the volume before proceeding. Detaching a Block Volume does not delete the volume or its stored data.

---

**Step 1: Verify the Data in the Mounted Block Volume**

Before detaching the Block Volume, verify the existing data in the mounted directory.

1. Connect to the Compute Instance using PuTTY.
2. Open the mounted directory `/u01` and create a test file, if required.
3. Verify that the test file has been created.
4. Execute the following command to display the total disk space occupied by the directory in a human-readable format:

```bash
du -sh /u01
```

The command displays the total space used by the files and directories inside `/u01`.

In this lab, the output shows approximately **20 KB** of data.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f5fa1742-ba0a-4b4e-a174-9c20ccc17e2a" alt="Check the disk usage of the mounted /u01 directory" width="650">
</p>

---

**Step 2: Check the Block Volume Before Unmounting**

Before unmounting the Block Volume, execute the following commands in PuTTY:

```bash
lsblk
df -h
```

**Explanation:**

- `lsblk` displays the available block devices, partitions, logical volumes, and their mount points.
- `df -h` displays the filesystem size, used space, available space, and mount location in a human-readable format.

The screenshot shows the **60 GB Block Volume** identified as `sdb`, containing partition `sdb1` and logical volume `vg_u01-lv_u01`.

The logical volume is currently mounted at:

```text
/u01
```

The `df -h` output shows approximately **59 GB** of filesystem capacity associated with the mounted directory.

<p align="center">
  <img src="https://github.com/user-attachments/assets/343a60f7-eea4-4cf5-889f-37b0c7264bcf" alt="Verify the attached Block Volume using lsblk and df -h" width="900">
</p>

---

**Step 3: Unmount the Logical Volume**

The next step is to unmount the logical volume currently mounted at `/u01`.

Execute the following command:

```bash
umount /u01
```

If the command displays a permission error, switch to the root user:

```bash
sudo su - root
```

Now execute the unmount command again:

```bash
umount /u01
```

After successfully unmounting the filesystem, run:

```bash
lsblk
df -h
```

**Observation:**

- Before unmounting, `/u01` appeared as a mounted filesystem in the output of `df -h`.
- After unmounting, the `/u01` entry is no longer displayed in `df -h`.
- However, the 60 GB disk and its logical volume remain visible in `lsblk`, because the Block Volume is still connected to the instance.

This confirms that the filesystem has been unmounted, but the Block Volume has not yet been disconnected.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e775a6e1-c381-485f-bfac-363241882fd7" alt="Unmount /u01 and verify the filesystem is no longer mounted" width="900">
</p>

---

**Step 4: Obtain the iSCSI Disconnect Commands from OCI**

After unmounting the filesystem, the next step is to disconnect the iSCSI connection between the Block Volume and the Compute Instance.

1. Open the **OCI Console**.
2. Navigate to **Compute → Instances**.
3. Open the instance **hub-server1**.
4. Locate the **Attached block volumes** section.
5. Identify the Block Volume **server1_bv**.
6. Click the **three-dot menu (⋯)** beside the attached Block Volume.
7. Select **iSCSI commands & information**.
8. In the displayed window, locate the **Disconnect** section.
9. Copy the provided iSCSI disconnect commands.

The disconnect commands are specific to the Block Volume attachment and should be copied directly from the OCI Console.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7395d23f-1951-4397-a510-b45d26845bed" alt="Locate and copy the iSCSI disconnect commands from OCI" width="900">
</p>

---

**Step 5: Execute the iSCSI Disconnect Commands in PuTTY**

Return to the PuTTY terminal connected to **hub-server1**.

Paste and execute the iSCSI disconnect commands copied from the OCI Console.

These commands perform two operations:

1. **Logout:** Disconnect the active iSCSI session between the instance and Block Volume.
2. **Delete:** Remove the corresponding iSCSI node record from the instance.

After executing the disconnect commands, a successful logout message is displayed.

Now verify the block devices by running:

```bash
lsblk
```

**Observation:**

The 60 GB Block Volume previously identified as `sdb`, along with its partition and logical volume, is no longer displayed in the `lsblk` output.

This confirms that the Block Volume has been disconnected from the Linux instance.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fdd6e4b8-7388-4e4f-bb9e-5bda21a95902" alt="Disconnect the iSCSI session and verify that the Block Volume is no longer visible" width="900">
</p>

---

**Step 6: Remove the Block Volume Entry from /etc/fstab**

Before completing the detachment in OCI, remove the entry previously added to the `/etc/fstab` file during the Block Volume mounting process.

The `fstab` file contains filesystem configuration details used for mounting filesystems, including during system startup.

If the entry for the disconnected Block Volume remains in this file, it may cause mounting errors or affect the instance during reboot.

Follow these steps in PuTTY:

**1. Switch to the root user if not already logged in as root.**

```bash
sudo su - root
```

**2. Navigate to the /etc directory.**

```bash
cd /etc
```

**3. Display the files and directories inside /etc.**

```bash
ls -lrth
```

This command lists the directory contents in long format, sorted by modification time, with human-readable file sizes.

**4. View the contents of the fstab file.**

```bash
cat fstab
```

Identify the entry previously added for mounting the Block Volume at `/u01`.

**5. Open the fstab file using the vi editor.**

```bash
vi fstab
```

**6. Remove the Block Volume entry.**

Navigate to the last line containing the `/u01` mount configuration and delete that line.

Make sure to remove only the entry associated with the detached Block Volume. Do not modify entries belonging to the boot volume or other filesystems.

**7. Save and exit the file.**

Press `Esc`, type:

```vim
:wq
```

Then press **Enter**.

**8. Verify the updated file.**

```bash
cat fstab
```

Confirm that the `/u01` mount entry has been removed.

The Linux-side detachment procedure is now complete.

---

**Step 7: Detach the Block Volume from the OCI Console**

Return to the **OCI Console** and open the **Attached block volumes** section of the Compute Instance.

1. Locate the Block Volume **server1_bv**.
2. Click the **three-dot menu (⋯)** beside the volume.
3. Select **Detach**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/43a91b55-0001-45eb-9225-da14fe91811a" alt="Select Detach from the Block Volume attachment menu" width="900">
</p>

---

**Step 8: Confirm the Block Volume Detachment**

After selecting **Detach**, a confirmation window titled **Detach block volume** appears.

The warning reminds users to:

- Unmount the filesystem before detaching.
- Disconnect the iSCSI session.
- Remove the corresponding entry from `/etc/fstab`, if configured.

Since these operations have already been completed, click **Detach volume** to confirm the detachment.

<p align="center">
  <img src="https://github.com/user-attachments/assets/dfe576ef-fa50-4c78-9bd2-8930a9e548d6" alt="Confirm detachment by clicking Detach volume" width="800">
</p>

---

**Step 9: Verify the Final Block Volume Status**

After confirming the detachment, OCI begins processing the request.

The Block Volume attachment initially displays the status:

```text
Detaching
```

This indicates that OCI is processing the detachment.

<p align="center">
  <img src="https://github.com/user-attachments/assets/09eedd3c-1fe0-4af2-b11e-460662174b0c" alt="Block Volume attachment showing Detaching status" width="900">
</p>

Once the operation completes successfully, the Block Volume attachment is removed from the instance's attached volumes list.

The Block Volume itself remains available under **Storage → Block Volumes**, where it can be attached to another compatible Compute Instance when required.

---

**Conclusion**

The Block Volume detachment process has been demonstrated by performing the following operations:

1. Verified the existing data in the mounted directory.
2. Checked the Block Volume and filesystem information using `lsblk` and `df -h`.
3. Unmounted the logical volume from `/u01`.
4. Retrieved the iSCSI disconnect commands from the OCI Console.
5. Executed the iSCSI disconnect commands and verified removal of the device.
6. Removed the Block Volume mount entry from `/etc/fstab`.
7. Initiated and confirmed the Block Volume detachment in OCI.
8. Verified the **Detaching** status in the OCI Console.

**Note:** Detaching a Block Volume removes its connection to the Compute Instance. It does not delete the Block Volume or its stored data.








