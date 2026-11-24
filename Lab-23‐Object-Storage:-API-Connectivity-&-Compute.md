# OCI Object Storage — Uploading Files and Folders from a Linux Server Using PuTTY and OCI CLI

This lab explains the backend procedure of sending files and folders from the Linux **`bastion-1`** server to the **`sample-bucket`** bucket in Oracle Cloud Infrastructure (OCI) Object Storage through a PuTTY terminal and the **OCI Command Line Interface (CLI)**. A directory named `scripts` is created with a sample file, packaged as a TAR archive, and uploaded to the bucket. The steps also demonstrate how the source's OCI identity is established and authorized before the transfer is accepted.

**Lab environment:** Oracle Linux on `bastion-1`; PuTTY SSH client; Object Storage bucket `sample-bucket`; compartment `ComputeandStorage`; OCI region **US East (Ashburn)** (`us-ashburn-1`). The instructions follow the recorded lab procedure, including the initial errors, CLI reconfiguration, API key registration, and successful upload. All 43 supplied screenshots are included in the tutorial.

## Overview — how secure upload works

The source file is stored on a Linux server, but **a Linux server does not automatically have permission to send data to an Object Storage bucket**. The OCI CLI must identify an authorized OCI principal, sign its requests, and connect to the Object Storage API over HTTPS. OCI verifies the signature and checks the principal's IAM permissions for the target bucket. <https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm>

**Why the source identity must be established:** Before `bastion-1` sends a file to a bucket, OCI must verify **who is requesting the operation** and **whether that identity is allowed to create an object in the destination bucket**. Merely knowing the bucket name does not provide upload permission. This protects the bucket from unauthorized changes and helps OCI attribute the request to the authenticated identity. 

**There are two distinct authentication stages in this lab:**

- **PuTTY to `bastion-1` (SSH):** The SSH key proves that the client may log in to the Linux instance. It does **not** authorize Object Storage API calls.
- **`bastion-1` to OCI Object Storage (API signing):** The OCI CLI signs requests using the private API signing key stored on the server. OCI verifies them using the public API key registered against the OCI IAM user. An IAM policy must separately permit that user or one of its groups to create objects in the relevant compartment.

The `~/.oci/config` file specifies which **user OCID**, **tenancy OCID**, **region**, **key fingerprint**, and **private-key path** the CLI should use. The API request is **cryptographically signed** with the private key. OCI uses the registered public key and fingerprint to verify the signature, then evaluates IAM policy permissions. The data transfer itself occurs over **HTTPS/TLS**, not through the PuTTY session. The private key must remain on the server and **must never be uploaded to the OCI Console, Object Storage, GitHub, or shared publicly**. Only the public key is registered with the IAM user. **The actual identity authenticated here is the configured OCI user, not the Linux hostname `bastion-1`.** The Linux `root` user used in PuTTY and the OCI IAM user shown in the Console are different identities. Other authentication methods, such as **instance principals**, are possible but are not used in this lab. <https://docs.oracle.com/en-us/iaas/Content/API/Concepts/sdk_authentication_methods.htm>

![Secure OCI CLI authentication and authorization](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-upload-authentication.png)

A basic upload policy for a suitable OCI IAM group is shown below only as a **reference example**; the screenshot sequence does not show this policy being created. Replace `ObjectUploaders` with the actual group (and specify the identity domain in the policy if required by the tenancy configuration):

```text
Allow group ObjectUploaders to manage objects in compartment ComputeandStorage
```

This grants broader object-management permissions than upload-only access. It is illustrative, **not a policy shown as created during this lab**. Production environments should apply least-privilege permissions and, where appropriate, scope access to the intended bucket. **A valid API key alone is not sufficient without the required IAM permission.** <https://docs.oracle.com/en-us/iaas/Content/Identity/policiescommon/commonpolicies.htm>

## Prepare the Linux files and archive
**Step 1 — Connect to the server and create a directory**

Connect through PuTTY using the `opc` user and the instance SSH key. In the recorded lab, the root shell is opened with `sudo su - root`. Create a directory named `scripts` in the root user's home directory (`/root`). Run `ls -lrth` to verify its existence. The listing shows `scripts` with directory permissions beginning with `d`.

```bash
sudo su - root
ls -lrth
mkdir scripts
ls -lrth
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-01.png" alt="OCI Object Storage backend lab screenshot 01" width="940"></p>

**Step 2 — Create a sample file inside the directory**

Move inside `scripts`, create an empty file called `random.txt` using `touch`, and list the directory. The screenshot confirms the file is present with size `0` bytes. An empty file is suitable for verifying the archive operation.

```bash
cd scripts
touch random.txt
ls -lrth
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-02.png" alt="OCI Object Storage backend lab screenshot 02" width="940"></p>

**Step 3 — Create the first TAR archive**

Return to `/root` and package the entire `scripts` directory in a TAR archive named **`scripts22112026.tar`**. In the example, **`22112026`** is the date label used in the filename. Using a date in backup/archive names makes them easier to identify, though it is a naming convention rather than an OCI requirement. The `-c` option creates the archive, `-v` displays included paths, and `-f` supplies the archive filename. The terminal shows both `scripts/` and `scripts/random.txt`, followed by the newly created archive.

```bash
cd
tar -cvf scripts22112026.tar scripts
ls -lrth
```

**Observation:** **Archive format clarification:** The command creates a **TAR archive**, not a ZIP file. `tar -cvf` combines files and directories **without compression**; a `.tar.gz` or `.zip` would require a different command. A file does not have to be archived at all to upload to Object Storage. **In this particular lab**, archiving the folder preserves its structure in **one Object Storage object**.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-03.png" alt="OCI Object Storage backend lab screenshot 03" width="940"></p>

**Step 4 — Create another archive for comparison**

Create a second dated archive of the **same `scripts` folder** using the filename **`scripts23112026.tar`**. The two filenames carry the labels **22 November 2026** and **23 November 2026**; these labels do not prove that the files were physically created on those different dates. The terminal confirms that both `.tar` files exist. They are **two archives, not two separate folders**. Only `scripts22112026.tar` is uploaded in the demonstrated procedure.

```bash
tar -cvf scripts23112026.tar scripts
ls -lrth
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-04.png" alt="OCI Object Storage backend lab screenshot 04" width="940"></p>

![Diagram: a TAR archive is uploaded as one object](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-tar-vs-objects.png)

## Install and configure OCI CLI

**Step 5 — Identify the missing OCI CLI**

An initial attempt to run `oci os object put` returns `-bash: oci: command not found`, indicating that the OCI CLI executable is not available in the current shell's command path. This is a **tool-installation or PATH issue**, not a bucket access denial. This is the same upload command used later in the procedure; it will work only after CLI installation, configuration, and permission checks are complete.

```bash
oci os object put -bn sample-bucket --file scripts22112026.tar
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-05.png" alt="OCI Object Storage backend lab screenshot 05" width="940"></p>

**Step 6 — Check or install Python 3**

Use `dnf` to ensure Python 3 is available on Oracle Linux. In the screenshot, Python is already installed; the package manager updates related packages and completes successfully.

```bash
sudo dnf install python3
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-06.png" alt="OCI Object Storage backend lab screenshot 06" width="940"></p>

**Step 7 — Install Python pip**

Install `python3-pip` so Python packages can be installed from the terminal. The command reports a completed transaction.

```bash
dnf install python3-pip
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-07.png" alt="OCI Object Storage backend lab screenshot 07" width="940"></p>

**Step 8 — Install the OCI CLI package**

The lab installs OCI CLI and its dependencies with the Python package manager. The images show download progress, installation of the package dependencies, and the final success message. **The pip warning about installing as root is important**: the command worked in this lab, but on production servers prefer Oracle's documented CLI installation method or an isolated Python environment to avoid clashes with operating-system packages.

```bash
python3 -m pip install oci-cli --upgrade
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-08.png" alt="OCI Object Storage backend lab screenshot 08" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-09.png" alt="OCI Object Storage backend lab screenshot 09" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-10.png" alt="OCI Object Storage backend lab screenshot 10" width="940"></p>

**Step 9 — Verify OCI CLI installation**

Run `oci --version`. The recorded lab returns **`3.96.3`**, confirming that the CLI executable can now be invoked.

```bash
oci --version
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-11.png" alt="OCI Object Storage backend lab screenshot 11" width="940"></p>

**Step 10 — Understand the missing configuration error**

Running the upload command again results in `Could not find config file at /root/.oci/config`. The CLI is installed, but the root account does not yet have a complete configuration file. This is **different from** the earlier `command not found` error. The CLI offers to create a configuration file. In the lab, respond **`y`** to create it and **`n`** to the optional browser-login setup so that the CLI begins the **manual API key configuration** walkthrough. At the config-location prompt, pressing **Enter** accepts the suggested location `/root/.oci/config`.

```bash
oci os object put -bn sample-bucket --file scripts22112026.tar
```

**Observation:** The `~/.oci` location depends on the Linux account executing the CLI. Because the lab is running as `root`, `~` refers to `/root`. A configuration for `opc` under `/home/opc/.oci/` is not automatically used by root.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-12.png" alt="OCI Object Storage backend lab screenshot 12" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-13.png" alt="OCI Object Storage backend lab screenshot 13" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-14.png" alt="OCI Object Storage backend lab screenshot 14" width="940"></p>

**Step 11 — Find the OCI user OCID**

In the OCI Console, open the profile menu and navigate to **My profile/User settings**. Locate the **User OCID** in the profile details and copy it into the corresponding PuTTY `oci setup config` prompt. The OCID identifies the IAM user whose public signing key will be registered.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-15.png" alt="OCI Object Storage backend lab screenshot 15" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-16.png" alt="OCI Object Storage backend lab screenshot 16" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-17.png" alt="OCI Object Storage backend lab screenshot 17" width="940"></p>

**Step 12 — Find the tenancy OCID**

Open the tenancy details from the profile menu. Copy the **Tenancy OCID** shown under General Information and enter it at the CLI prompt. The tenancy OCID identifies the OCI account in which the user and resources exist; it is not the user OCID.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-18.png" alt="OCI Object Storage backend lab screenshot 18" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-19.png" alt="OCI Object Storage backend lab screenshot 19" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-20.png" alt="OCI Object Storage backend lab screenshot 20" width="940"></p>

**Step 13 — Choose the correct region**

Use the Console's region selector, or **Manage regions**, to check the region code. The screenshots show **US East (Ashburn)**, identified as **`us-ashburn-1`**. In the interactive CLI region list for the lab, this region is selected by index **72**. Because the numbered list can change between CLI releases, choosing the explicit region string is also acceptable. The target bucket must be addressed in the correct region. In the screenshots the OCI region selector shows that the tenancy is subscribed to **US East (Ashburn)**. Do not assume that the CLI region selection is based on the machine's physical location.

```bash
# Region used in this lab:
us-ashburn-1
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-21.png" alt="OCI Object Storage backend lab screenshot 21" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-22.png" alt="OCI Object Storage backend lab screenshot 22" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-23.png" alt="OCI Object Storage backend lab screenshot 23" width="940"></p>

**Step 14 — Generate the API signing key pair**

Answer **`y`** when the CLI asks whether to generate an API signing RSA key pair. Accept `/root/.oci` as the destination folder and `oci_api_key` as the base name. The CLI writes a **public key** (`oci_api_key_public.pem`) and a **private key** (`oci_api_key.pem`), and displays a key **fingerprint**. The public key must later be registered in the OCI Console. In this classroom lab, the passphrase field was left blank to simplify the interactive setup. This does **not** mean passphrases are unsuitable when many keys exist: on real systems use appropriate secret management, restricted permissions, and organizational security requirements.

```bash
# The CLI produces files similar to:
/root/.oci/oci_api_key_public.pem
/root/.oci/oci_api_key.pem
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-24.png" alt="OCI Object Storage backend lab screenshot 24" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-25.png" alt="OCI Object Storage backend lab screenshot 25" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-26.png" alt="OCI Object Storage backend lab screenshot 26" width="940"></p>

**Step 15 — Check the generated key files and investigate the missing configuration**

After the first setup, open `/root/.oci` and list its contents. The screenshot shows `oci_api_key_public.pem` and `oci_api_key.pem`, but the expected `config` file was **not present in this directory at that point in the recorded lab**. Earlier output indicated that a configuration had been written, so the correct location had to be checked. Use an **absolute path**: `cd root/.oci` is not the same as `cd /root/.oci`.

```bash
cd /root/.oci
ls -lrth
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-27.png" alt="OCI Object Storage backend lab screenshot 27: the key files and the missing config" width="940"></p>

**Step 15A — Run OCI CLI configuration again (as performed in the lab)**

The terminal screenshots show a second run of `oci setup config` to create the intended `/root/.oci/config` file. The screenshots also show overwriting the existing signing key files. **Overwriting is not normally necessary and should be avoided on a configured server** because an already-registered public key would stop matching the replacement private key. If keys have been regenerated, the new public key must be registered with the configured OCI user.

```bash
oci setup config
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-29.png" alt="OCI Object Storage backend lab screenshot 29: repeated OCI CLI setup" width="940"></p>

**Step 15B — Inspect the final configuration and match the identity fields**

Once setup is complete, inspect the `.oci` folder. The final configuration contains the following entries: `user`, `fingerprint`, `key_file`, `tenancy`, and `region`. Their actual values must match the **OCI user and API signing key** used in the Console. The `key_file` value must point to the **local private key**, not the public key.

```bash
cd /root/.oci
ls -lrth
cat config
```

```ini
[DEFAULT]
user=<OCI_USER_OCID>
fingerprint=<REGISTERED_API_KEY_FINGERPRINT>
key_file=/root/.oci/oci_api_key.pem
tenancy=<OCI_TENANCY_OCID>
region=us-ashburn-1
```

**Observation:** The example above replaces account-specific OCIDs and the fingerprint with placeholders; the actual screenshot shows the values used in the lab. Running `oci setup config` repeatedly is **not** a standard requirement for transferring additional files once the credentials and configuration work.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-28.png" alt="OCI Object Storage backend lab screenshot 28: the final config content" width="940"></p>

## Register the public API key in OCI Console

**Step 16 — Open Identity & Security and select the identity domain**

In the Console, open the **burger menu → Identity & Security → Domains**, select the **tenancy root compartment** in the filter, and open the **Default** identity domain used by this lab. The first Domains screenshot still has `ComputeandStorage` selected and shows no items; switching the filter to the tenancy's root compartment reveals the `Default` domain.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-30.png" alt="OCI Object Storage backend lab screenshot 30" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-31.png" alt="OCI Object Storage backend lab screenshot 31" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-32.png" alt="OCI Object Storage backend lab screenshot 32" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-33.png" alt="OCI Object Storage backend lab screenshot 33" width="940"></p>

**Step 17 — Locate the IAM user and API keys**

Inside the Default domain, choose **User management**, select the intended user, and open the **API keys** tab. In the lab this is the OCI user whose OCID was entered during CLI configuration, **not** the Linux `root` user logged in through PuTTY. Uploading a public key against a different OCI user can cause authentication to fail.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-34.png" alt="OCI Object Storage backend lab screenshot 34" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-35.png" alt="OCI Object Storage backend lab screenshot 35" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-36.png" alt="OCI Object Storage backend lab screenshot 36" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-37.png" alt="OCI Object Storage backend lab screenshot 37" width="940"></p>

**Step 18 — Register the public key and compare the fingerprint**

Select **Add API key**, choose **Paste a public key**, and paste the full contents of the generated `/root/.oci/oci_api_key_public.pem`, including the BEGIN/END PUBLIC KEY lines. Click **Add**. The Console then displays the fingerprint and a configuration-file preview. Compare the Console preview with `/root/.oci/config`: the **user OCID**, **tenancy OCID**, **region**, and especially the **key fingerprint** must match the identity and API signing key the CLI will use. The screenshot compares the Console's configuration preview with the server's `cat config` output and the public key content. This is the key verification step establishing that the CLI will sign requests as the intended OCI user. The preview's placeholder `key_file` must be replaced with the real local private-key path in an actual configuration file.

```bash
cd /root/.oci
cat oci_api_key_public.pem
cat config
chmod 700 /root/.oci
chmod 600 /root/.oci/config /root/.oci/oci_api_key.pem
```

**Observation:** The key uploaded to the Console is **PUBLIC**. Never paste the private key file (`oci_api_key.pem`) into the Console. Restrict read access to the private key and ensure the CLI can make outbound HTTPS requests to the OCI service.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-38.png" alt="OCI Object Storage backend lab screenshot 38" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-39.png" alt="OCI Object Storage backend lab screenshot 39" width="940"></p>

## Upload the archive and verify the result

**Step 19 — Upload from `bastion-1` using the OCI CLI**

Return to the root user's home directory, confirm the archive exists, and run the original command. This time the CLI completes with `Uploading object ... 100%` and returns fields including **`etag`**, **`last-modified`**, and **`opc-content-md5`**. These are concrete signs of a completed upload request; the screenshot shows the progress bar reaching **100%**. At this stage, both CLI authentication and IAM authorization have succeeded for that upload.

```bash
cd /root
ls -lrth
oci os object put -bn sample-bucket --file scripts22112026.tar
```

**Observation:** The CLI authenticates the configured IAM user, not merely the Linux server hostname. The API signing key establishes the user identity, IAM grants the required action, and HTTPS protects data in transit.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-40.png" alt="OCI Object Storage backend lab screenshot 40" width="940"></p>

**Step 20 — Verify the uploaded object in the OCI Console**

Open **Storage → Buckets**, select compartment `ComputeandStorage`, and click **`sample-bucket`**. On the **Objects** tab, the new object **`scripts22112026.tar`** appears next to the previously uploaded PNG file. The screenshot shows the archive listed at approximately **10 KiB**, in the **Standard** storage tier, with a **November 21, 2026** last-modified timestamp. This provides the final Console-side verification that the file sent from `bastion-1` is present in the bucket. The `scripts23112026.tar` archive is **not** shown as uploaded.

```bash
# Optional CLI verification (requires object-list permission):
oci os object list -bn sample-bucket

# Optional archive inspection on the Linux server:
tar -tvf /root/scripts22112026.tar
```

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-41.png" alt="OCI Object Storage backend lab screenshot 41" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-42.png" alt="OCI Object Storage backend lab screenshot 42" width="940"></p>

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/object-storage-backend-43.png" alt="OCI Object Storage backend lab screenshot 43" width="940"></p>

**Important difference between uploading a folder and uploading a TAR archive:** In this lab, `scripts/` is archived into `scripts22112026.tar`, so the bucket receives **one `.tar` object**, with `random.txt` stored *inside* the archive. OCI does not extract that TAR automatically. To upload each file under a directory as an individual object, the OCI CLI also supports:

```bash
oci os object bulk-upload -bn sample-bucket --src-dir /root/scripts
```

This alternative is for comparison and is **not shown as performed** in the screenshots. See Oracle's [bulk-upload CLI reference](https://docs.oracle.com/en-us/iaas/tools/oci-cli/latest/oci_cli_docs/cmdref/os/object/bulk-upload.html).

**Troubleshooting summary:** `oci: command not found` means the executable is unavailable; `Could not find config file` means authentication settings are not present for the current Linux user; a mismatched fingerprint or unregistered public key can prevent API authentication; and an IAM policy denial prevents authorized object creation even if a key is valid. An active retention policy may restrict overwriting or deleting objects, but it does not inherently prevent uploading a new object with a distinct name.

**Security note for publication:** A successful lab configuration does not make a general-purpose root account and an unencrypted private key a preferred production design. Use sample identities in public documentation and never publish a private API signing key, private-key passphrase, session token, or an access-bearing Object Storage pre-authenticated-request URL. Public signing keys and OCIDs are identifiers rather than private signing secrets, but avoid sharing unnecessary account details in public repositories.

