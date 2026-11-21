# OCI Object Storage — Concepts, Bucket Creation and Management

Oracle Cloud Infrastructure (OCI) Object Storage is a cloud service used to store and retrieve data as **objects**. Each object contains the uploaded data and associated information (metadata), and objects are organized inside **buckets**. Common examples include images (`.jpg`, `.png`), PDF documents, ZIP files, reports, application files, logs, and backups.

## 1. Understanding Object Storage

**Structured and unstructured data**

Data stored in the cloud can be described as **structured** or **unstructured**, depending on how its contents are organized.

| Data type | Meaning | Examples |
| --- | --- | --- |
| **Structured data** | Data arranged in a defined format, commonly with fields, rows, and columns. This makes it easier to search, filter, and process individual values. | Customer records in a database table, transaction details, a CSV file. |
| **Unstructured data** | Data that does not follow a fixed table of predefined fields and columns. It is generally stored and handled as a complete file. | Images (`.jpg`, `.png`), PDF documents, videos, and ZIP archives. |

**Simple illustration**

```text
                           DATA
                             |
                  +----------+----------+
                  |                     |
            STRUCTURED              UNSTRUCTURED
            (defined fields)        (no fixed table)
                  |                     |
            Database table          Images, PDF, ZIP
            ID | Name | Cost        Photo.jpg
            01 | Asha | 1000        Report.pdf
            02 | Ravi | 1500        Backup.zip
```

**How this relates to OCI:** Block Volume provides **block-level storage**, which an operating system can organize into files and folders. Object Storage stores data as **objects inside buckets** and is commonly used for images, documents, archives, and backups. **These are storage methods, not strict data-type categories:** a Block Volume can contain unstructured files, and Object Storage can also hold structured data saved as CSV or other files. Merely placing a file inside a folder does not make its contents structured.

**Block Volume and Object Storage are different methods of storing and accessing data.** A block volume is attached to a compute instance and can be formatted with a file system to store files and folders. Object Storage keeps uploaded data as individually named objects in buckets, which applications and users access through OCI interfaces and APIs. Both can hold different file formats; the important distinction is the **storage and access method**, not whether the contents must be structured or unstructured.

| Block Volume | Object Storage |
| --- | --- |
| Provides block-level storage to an instance. | Stores data as objects inside buckets. |
| Commonly used for operating system disks, application data, and workloads requiring disk access. | Commonly used for images, documents, backups, logs, and other files. |
| The operating system can organize data into files and directories after mounting the volume. | Objects are managed using their names, metadata, and storage tiers. |
| Costs depend on provisioned capacity and selected performance configuration. | Costs depend on storage tier, usage, requests, retrievals, and applicable allowances. |

![Illustration: OCI Object Storage organization](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-object-storage-concepts.png)

**Cost comparison shown in the OCI Cost Estimator**

The supplied screenshots compare **200 GB** of storage using the estimator settings illustrated below. The estimates are examples in **Indian rupees (INR)**, not fixed rates for every account or region.

| Storage option | Capacity | Estimated monthly cost in screenshots |
| --- | ---: | ---: |
| Block Volume — Balanced, 10 VPU/GB | 200 GB | **₹812.13** |
| Object Storage — Standard | 200 GB | **₹462.92** |
| Object Storage — Infrequent Access | 200 GB | **₹181.54** |
| Object Storage — Archive | 200 GB | **₹47.20** |

The Block Volume example uses the **Balanced** performance level. The Object Storage examples show progressively lower storage estimates for Standard, Infrequent Access, and Archive. **Lower monthly storage cost does not automatically mean lower total cost**: infrequent retrieval, minimum retention, requests, and other billing conditions can matter. The estimator is used for planning, while actual charges depend on usage and the current Oracle rate card. A Block Volume should not be replaced with Object Storage solely because the displayed storage price is lower.

**Screenshot 1 — Block Volume cost estimate:** 200 GB, Balanced performance, 10 VPU/GB, ₹812.13 per month.

![Block Volume 200 GB estimate](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage1.png)

**Screenshot 2 — Comparison of Object Storage and Block Volume entries in the estimator.**

![Object Storage and Block Volume estimate comparison](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage2.png)

**Screenshot 3 — Storage tier choices available in the Object Storage estimator.**

![Standard, Infrequent Access and Archive selections](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage3.png)

**Screenshot 4 — Infrequent Access estimate:** 200 GB and ₹181.54 per month.

![Infrequent Access 200 GB monthly estimate](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage4.png)

**Screenshot 5 — Archive estimate:** 200 GB and ₹47.20 per month.

![Archive 200 GB monthly estimate](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage5.png)

**Object Storage tiers**

OCI provides three main storage tiers for objects:

| Tier | Typical use | Access and cost considerations |
| --- | --- | --- |
| **Standard** | Data accessed frequently or regularly, such as current application files and documents. | Immediate access. Higher storage rate; no minimum storage-retention period. |
| **Infrequent Access** | Important data needed occasionally, such as infrequently used reports and backups. | Immediate access, lower storage rate, retrieval charges, and a **31-day minimum retention** period. |
| **Archive** | Long-term data and backups accessed rarely, such as historical records for recovery or compliance. | Lowest storage rate; objects must be **restored before they can be read** and have a **90-day minimum retention** period. |

![Illustration: Standard, Infrequent Access, and Archive tiers](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-storage-tiers.png)

**Important:** The **default bucket tier** offered during bucket creation is **Standard or Archive**. Infrequent Access is a storage tier that can be assigned to objects in a Standard-tier bucket or reached through permitted movement rules and auto-tiering. These are not three separate default-bucket choices.

## 2. Creating a bucket in OCI

A **bucket** is a logical container inside Object Storage where objects are uploaded and maintained. In this lab, the bucket is created in the `ComputeandStorage` compartment and is named **`sample-bucket`**.

**Step 1 — Open the OCI navigation menu**

Sign in to the OCI Console, check the desired region, and select the navigation menu (the three horizontal lines at the top-left corner).

![Open the OCI navigation menu](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage6.png)

**Step 2 — Navigate to Object Storage**

In the navigation menu, choose **Storage**, and under **Object Storage & Archive Storage**, select **Buckets**.

![Navigation menu: Storage to Buckets](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage7.png)

**Step 3 — Select the compartment and start creating a bucket**

On the **Buckets** page, confirm that the applied compartment filter is **`ComputeandStorage`**. Click **Create bucket**. The compartment is the OCI resource grouping in which this bucket is created.

![Compartment filter and Create bucket button](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage8.png)

**Step 4 — Enter the bucket's basic settings**

The **Create bucket** form appears. Enter the required values:

| Field | Selection in this lab | Explanation |
| --- | --- | --- |
| **Bucket name** | `sample-bucket` | Identifies this bucket. The form may initially suggest an autogenerated name; replace it with the desired name. |
| **Bucket scope** | `Namespace` | The name must be unique within the tenancy's Object Storage namespace in the selected region. |
| **Default storage tier** | `Standard` | New objects use Standard storage by default unless an allowed object-level tier is explicitly chosen. |

**Bucket scope explained:**

- **Namespace:** The bucket name needs to be unique within the tenancy and region. It supports path-style bucket access.
- **Region:** The bucket name must be unique across tenancies in that region, and supports path-style as well as virtual-hosted-style URLs.

A tenancy receives a system-generated **Object Storage namespace** (for example, `ido89grcwtd9` in the screenshots). This is **not the same as the compartment**. The namespace helps identify the tenancy's Object Storage service, while a compartment organizes and controls access to OCI resources.

**Screenshot 9 — Main Create bucket form and available settings.**

![Create bucket main form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage9.png)

**Screenshot 10 — Bucket name, scope, tier, and configuration switches.** The autogenerated name visible in some early screenshots is an interim form value; the bucket finally used in the lab is `sample-bucket`.

![Bucket creation configuration options](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage10.png)

**Step 5 — Review the optional bucket settings**

**A. Enable auto-tiering**

Auto-tiering helps reduce storage costs by moving eligible objects from **Standard** to **Infrequent Access** when they have not been accessed for the qualifying period. In OCI, objects generally must be **larger than 1 MiB** and meet access requirements; objects not read for **31 days** can be moved. It is configured at the bucket level and does **not** automatically mean moving all objects to Archive.

![Auto-tiering option](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-1.png)

**B. Enable object versioning**

With versioning enabled, OCI preserves earlier versions when an object with the same name is uploaded again. Versioning also supports recovering objects affected by ordinary deletion by retaining versions and using a delete marker. When versioning is **disabled**, an overwrite does not preserve the old object version. When versioning is **suspended**, no new versions are created, but previously saved versions remain until separately removed.

For example: `report.pdf` (Version 1) → updated `report.pdf` (Version 2) → Version 1 remains available while versioning is enabled. **Stored previous versions also consume storage and may incur charges.**

![Object versioning option](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-2.png)

**C. Emit object events**

This option allows OCI Events to react to changes involving objects, so suitable event rules can trigger actions or automation. It does not itself define an automation workflow; an Events rule and its target actions must be configured.

![Emit object events option](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-3.png)

**D. Uncommitted multipart uploads cleanup**

Large objects can be uploaded in multiple parts. If an upload is abandoned before completion, unused parts can remain. This setting creates a lifecycle rule to **delete unfinished multipart uploads older than seven days**. It is a cleanup feature, not the setting that enables multipart uploads.

![Uncommitted multipart uploads cleanup option](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-4.png)

**E. Encryption**

Encryption protects stored information by converting it into a form that cannot be understood without the necessary cryptographic key. The form offers:

- **Oracle-managed keys:** Oracle manages the encryption keys used for the bucket.
- **Customer-managed keys:** The organization selects a key managed through OCI Vault and must have the required access to that key.

For this lab, **Encrypt using Oracle managed keys** is selected.

![Encryption key choices](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-5.png)

**F. Tags**

Tags help identify, organize, and track resources for administration and cost analysis. Click **Add tag** when a tag is required. For example, the additional form screenshot illustrates a **defined tag** with namespace `amazontag`, key `environment`, and value `test`. This tag example is separate from the basic bucket settings used for this demonstration.

![Add tag control](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-6.png)

![Example of a defined tag on the bucket form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-9.png)

**Step 6 — Create the bucket**

After verifying the values, click **Create bucket**. The final configuration screenshot for this lab shows `sample-bucket`, **Namespace** scope, **Standard** tier, and both **Auto-tiering** and **Object versioning** enabled. Other settings can be enabled or left at their defaults as appropriate.

![Create bucket button](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-7.png)

![Final sample-bucket creation settings](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/create-bucket-8.png)

**Step 7 — Verify the newly created bucket**

After creation, the **Buckets** page displays `sample-bucket` with the **Standard** default storage tier and **Private** visibility. Open the bucket name to view its details.

![Bucket created successfully in the compartment](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage11.png)

Under **Details**, review the namespace, compartment, creation time, bucket scope, storage tier, visibility, encryption, auto-tiering and versioning settings. **Private visibility** means that objects are not publicly accessible by default; actual access still depends on authorization or any deliberately created sharing mechanism.

![Bucket details and feature status](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage12.png)

At this stage, the **Usage** information shows no uploaded objects. Object count and storage size are approximate statistics updated periodically, so they can lag behind recent changes.

![Initial bucket usage statistics](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage13.png)

The feature section confirms that **Object versioning** is enabled in this lab.

![Enabled object versioning](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage14.png)

## 3. Uploading objects to the bucket

In OCI Object Storage, the uploaded files are referred to as **objects**. Files of many formats can be uploaded, subject to the service's limits and the user's permissions.

**Step 1 — Open the Objects tab**

Inside `sample-bucket`, click **Objects**.

![Navigate to the Objects tab](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage15.png)

**Step 2 — Select Upload objects**

The Objects page initially shows **No items to display** because the bucket is empty. Click **Upload objects**.

![Upload objects in the empty bucket](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage16.png)

**Step 3 — Select a file and the storage tier**

In the upload form, select **Standard** as the storage tier for this demonstration. The **Object name prefix** can be left blank, and **Additional checksum** remains **None**. Under **Choose Files from your Computer**, select the file to upload. The lab uses:

`Myntra Tag-Based Cost Aggregation Diagram.png`

This is a PNG image, but the same upload method applies to other supported files such as PDFs and ZIP archives.

![Select upload settings and file](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage17.png)

**Step 4 — Click Next**

After the selected file appears in the upload list, click **Next**.

![Proceed to upload review](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage18.png)

**Step 5 — Review and upload**

Verify the file name and size in **Review and upload files**, then click **Upload objects**.

![Confirm the file upload](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage19.png)

**Step 6 — Confirm completion and close**

Wait until the transfer status reaches **100%** and shows **Done**. Click **Close**.

![File upload completed successfully](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage20.png)

The **Objects** list now displays the uploaded PNG file, approximately **1.2 MiB**, in the **Standard** storage tier. This verifies that the object is present in `sample-bucket`.

![Uploaded object appears in the bucket](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage21.png)

## 4. Sharing a private object with a pre-authenticated request (PAR)

A **pre-authenticated request (PAR)** provides a time-limited URL through which a person can access specified Object Storage resources **without their own OCI credentials**. The request can be limited to a particular object, a set of objects with a prefix, or a bucket, and can allow read, write, or read-and-write operations depending on the configuration.

**Security consideration:** A PAR is a **bearer URL**: anyone who obtains a working link can use the access it grants. Share it only with the intended person, select the minimum permissions required, and use a suitable expiry. The access token is deliberately **redacted** in the screenshots included with this wiki.

![Diagram: sharing an object through a PAR](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-preauthenticated-request.png)

**Step 1 — Navigate to Management**

Inside `sample-bucket`, select the **Management** tab.

![Open Management in the bucket](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage22.png)

**Step 2 — Create a pre-authenticated request**

Under **Pre-authenticated requests**, click **Create pre-authenticated request**.

![Create a pre-authenticated request](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage23.png)

**Step 3 — Configure the request**

Complete the fields for an **object-level read-only** link:

| Field | Example selected in this lab | Purpose |
| --- | --- | --- |
| **Name** | `par-sample-bucket` | Identifies the request in OCI. |
| **Target** | **Object** | Limits the request to one specific object. |
| **Object name** | `Myntra Tag-Based Cost Aggregation Diagram.png` | Must match the complete uploaded object name, **including `.png`**. |
| **Access type** | **Permit object reads** | Allows reading or downloading the object, not uploading or overwriting it. |
| **Expiration date** | **21 November 2026** | Date on which the temporary access expires. |
| **Expiration time** | **18:30 UTC** | Expiry time in UTC, as shown in the OCI form. |

The target options are **Bucket**, **Object**, and **Objects with prefix**. For this exercise, choose **Object** rather than allowing access to every object in the bucket. Access-type choices are **Permit object reads**, **Permit object writes**, and **Permit object reads and writes**.

**Screenshot 24 — PAR form and access options.** The first view shows the object name without its `.png` extension; the completed form below shows the corrected full name.

![PAR initial configuration and access choices](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage24.png)

**Screenshot 25 — Complete object name including the extension.**

![PAR form with the correct full object name](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage25.png)

**Screenshot 28 — Final PAR settings before creation.** Check the object name, read permission, and expiry; click **Create pre-authenticated request**.

![Create the object-specific PAR](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage28.png)

**Step 4 — Copy the newly generated URL**

After creation, OCI displays **Pre-authenticated request details**. Select **Copy** to save the URL securely. The Console warning states that the URL **will not be shown again** in this dialog, so copy it at the time of creation. OCI may also recommend a dedicated endpoint; the lab's displayed endpoint illustrates the same PAR concept.

![Copy the PAR URL from the details dialog](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage26.png)

![PAR URL and Close button](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage30.png)

**Step 5 — Test the link in a browser**

Paste the copied URL into a browser to test the specified **read** access. For a PNG object, the browser can display the image if the URL, access type, and expiry are valid. The screenshot shows the uploaded diagram opening through the link without requiring the recipient to sign in to OCI.

**For documentation, use only a placeholder—not the active PAR URL:**

`https://objectstorage.<region>.oraclecloud.com/p/<REDACTED-TOKEN>/n/<namespace>/b/<bucket>/o/<object-name>`

![Paste the time-limited PAR URL in the browser](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage27.png)

![The PNG file viewed through the PAR URL](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage29.png)

**Step 6 — Check the request status**

Return to **Management → Pre-authenticated requests**. The created request should appear with its **Active** status, **Object** target, **Permit object reads** access type, and expiry date and time. The screenshot confirms the request was created; it does not mean the URL will remain valid beyond its configured expiry.

![Active PAR record, permissions, and expiry](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage31.png)

## 5. Bucket policies

Three relevant bucket-management features are **Lifecycle policies**, **Retention rules**, and **Replication policies**. They have different purposes:

![Diagram: lifecycle, retention, and replication](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/diagram-object-storage-policies.png)

**5.1 Lifecycle policy rules**

A lifecycle policy automates how objects are managed after a defined period. For example, OCI can move eligible objects to **Archive** or **Infrequent Access**, delete objects or previous versions, or remove incomplete multipart uploads. This can help control storage costs. An organization's retention needs should determine when data can be archived or deleted.

**Step 1 — Open Policies.** In `sample-bucket`, click the **Policies** tab.

![Navigate to Policies](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage32.png)

**Step 2 — Choose Create rule.** In **Lifecycle policy rules**, click **Create rule**.

![Create a lifecycle rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage33.png)

**Step 3 — Enter the lifecycle rule settings.** The lab uses the following example:

| Field | Lab value |
| --- | --- |
| **Name** | `lifecycle-rule-sample-bucket` |
| **Target** | **Latest Version of Objects** |
| **Lifecycle action** | **Move to archive** |
| **Number of days** | **30** |

The **Target** field presents three choices:

- **Latest Version of Objects:** Applies the rule to the latest version of matching objects, including objects added later when they meet the specified condition.
- **Previous Versions of Objects:** Applies to noncurrent versions kept through object versioning. Objects that become previous versions later can also be eligible under the rule.
- **Uncommitted multipart uploads:** Applies a cleanup rule to unfinished or failed multipart uploads; it is not used to archive a completed object.

The configured **Number of days** is the trigger interval for the chosen rule, based on the relevant object/version timestamps. Selecting Latest Versions is not the same as disabling versioning. The period should follow the organization's or client's storage policy.

![Lifecycle rule target, action, and duration](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage34.png)

**Step 4 — Confirm and create the rule.** Verify the final name and the values **Latest Version of Objects**, **Move to archive**, and **30 days**; then click **Create rule**.

![Final lifecycle rule settings](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage35.png)

**Step 5 — Confirm policy statements and create the lifecycle rule.** After the required IAM policy statements are added, OCI displays **“Policies added successfully.”** The console also notes that new policies may take some time to become effective. Click **Create rule** to complete the configuration.

![IAM policies added successfully and Create rule button](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage44.png)

**Step 6 — Verify the newly created lifecycle rule.** Under **Policies → Lifecycle policy rules**, the rule `lifecycle-rule-sample-bucket` is shown as **Enabled**. Its target is **Latest Version of Objects**, its action is **Move to Archive after 30 days**, and no object-name filter is specified, so it applies to eligible objects in the bucket. This confirms that the lifecycle rule was created; objects move when they meet the configured condition.

![Lifecycle rule created successfully and shown as Enabled](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage45.png)

**5.2 Retention rules**

A **retention rule** prevents protected objects or their metadata from being modified, overwritten, or deleted during the applicable retention period. It is useful when records must be preserved for an agreed duration or indefinitely.

- **Time-bound:** Protects each object for a specified duration, calculated from its last-modified time.
- **Indefinite:** Protects objects until the indefinite retention rule is deleted.

**An active retention rule protects data even when the separate rule-lock option is off.** The lock switch controls whether the **retention rule itself** can later be changed or removed. A locked time-bound rule is difficult to reverse: its retention duration can only be increased, and removing the rule requires deletion of the bucket after it can be emptied. Do not enable locking casually during a practice lab.

OCI does not allow an active retention rule on a bucket with **versioning enabled**. In this lab, versioning is **suspended** first. Earlier versions are not automatically deleted merely because versioning is suspended.

**Step 1 — Locate Retention rules and Create rule.** The Retention rules section is on the **Policies** page below Lifecycle policy rules. Confirm the area where the new rule will be created.

![Retention rules section and Create rule button](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage36.png)

**Step 2 — Suspend object versioning.** Go to the bucket's **Details** page, locate **Object versioning**, and click **Suspend**.

![Suspend object versioning](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage38.png)

**Step 3 — Confirm the suspension.** Review the warning and click **Suspend versioning**. Existing previous versions remain, but new overwrites no longer create versions while suspended.

![Confirm suspension of versioning](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage39.png)

**Step 4 — Complete the retention rule form.** Return to **Policies → Retention rules → Create rule**. Select **Time-bound**. The screenshots show an initial duration example and then the finalized lab setting:

| Field | Final lab value |
| --- | --- |
| **Name** | `retention-rule-sample-bucket` |
| **Retention rule type** | **Time-bound** |
| **Retention time amount** | **30** |
| **Retention time unit** | **Days** |
| **Enable retention rule lock** | **Off** |

![Retention rule types and lock option](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage37.png)

**Step 5 — Create the retention rule.** With **30 Days** selected and locking left **Off**, click **Create rule**.

![Create 30-day retention rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage40.png)

**Step 6 — Verify the rule.** The list shows `retention-rule-sample-bucket` with a **30 days** duration and **Unlocked** lock state. **Unlocked** does not mean object protection is disabled: the retention rule still applies while it is active.

![Created retention rule shown as Unlocked](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage41.png)

**5.3 Replication policy**

A **replication policy** automatically copies objects added to a **source bucket** to a configured **destination bucket**. It can be used to maintain a secondary copy for resilience or other organizational requirements. The destination is managed by the replication process, and storing the extra copy can result in additional storage charges. Replication is not automatically the most appropriate choice for every workload.

**Step 1 — Open the Replication policy section.** On **Policies**, find **Replication policy** and select **Create policy**.

![Replication policy section](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage42.png)

**Step 2 — Configure the destination and IAM permissions.** On the **Create replication policy** form, select:

| Field | What to provide |
| --- | --- |
| **Name** | A meaningful replication policy name. |
| **Destination region** | The region to which objects should be replicated. |
| **Destination bucket compartment** | The compartment containing the destination bucket. |
| **Destination bucket** | The existing bucket that will receive replicated objects. |

The destination bucket must be **created beforehand**. The OCI Console might display an IAM warning if permissions are not sufficient. The screenshot illustrates a suggested service-policy statement for the source service region and compartment:

```text
Allow service objectstorage-us-ashburn-1 to manage object-family in compartment ComputeandStorage
```

This is an example of a service authorization statement, **not a guarantee that it alone satisfies every source-and-destination replication configuration**. Verify the appropriate region, compartment, service, and user permissions with the tenancy administrator. After selecting valid settings, the **Create policy** button is used to submit the policy.

![Replication policy form and IAM warning](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/objstorage43.png)

**6. Summary**

| Feature | Main purpose | Lab example |
| --- | --- | --- |
| **Bucket** | Logical container for storing objects | `sample-bucket` in `ComputeandStorage` |
| **Standard tier** | Active or frequently used files | Uploaded diagram in Standard |
| **Infrequent Access** | Less frequently used data | Lower estimator storage cost for 200 GB |
| **Archive** | Rarely accessed, longer-term data | 200 GB estimator example and lifecycle archive action |
| **Versioning** | Preserve earlier object versions | Enabled during bucket creation, later suspended before retention |
| **Pre-authenticated request** | Share only permitted objects for a limited time | Read-only PAR for a PNG file |
| **Lifecycle rule** | Automate tier changes or deletion | Move latest versions to Archive after 30 days |
| **Retention rule** | Prevent changes/deletion for a retention period | Time-bound rule, 30 days, unlocked |
| **Replication policy** | Maintain copies in a destination bucket | Configuration form demonstrated; completion not shown |

