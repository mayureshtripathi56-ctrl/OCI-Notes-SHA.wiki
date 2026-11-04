# OCI Tags — Creating and Assigning Defined Tags

**Overview**

Tags are labels added to Oracle Cloud Infrastructure (OCI) resources to identify, organize, monitor and track them. They can be applied when a service is created or added to an existing service. One important use of tags is **cost tracking**, which helps identify charges associated with an application, project or environment.

**Example — Myntra application**

Suppose the **Myntra** application uses resources across four compartments: **C1, C2, C3 and C4**.

Instead of checking each compartment separately, resources belonging to this application can be identified with a common tag, allowing costs to be grouped and viewed together using OCI Cost Analysis, subject to cost-tracking configuration and reporting availability.

In this illustrative diagram, the four compartments are shown at ₹200 each, giving a combined total of **₹800**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-myntra-cost-example.png" alt="Myntra application: four compartments and combined tag-based cost of ₹800" width="900">
</p>

**Types of Tags**

OCI supports two commonly used types of tags:

1. **Free-form Tags:** Simple key–value labels entered directly on resources, without creating a tag namespace first.

2. **Defined Tags:** Tags created and managed using tag namespaces and tag key definitions. They provide greater control and consistency and can support cost tracking.

**Types of Values Used with Defined Tags**

1. **Static Value:** The user enters a string when assigning the tag. In this lab, the `owner` key uses a static value.

2. **A List of Values:** The user selects a value from a predefined list. In this lab, the `environment` key uses the following values:

   - `test` — Testing environment
   - `prod` — Production environment
   - `dev` — Development environment
   - `uat` — User Acceptance Testing environment

A predefined list helps maintain uniform tag values and prevents different users from entering inconsistent names for the same environment.

**Tag Namespace, Tag Key and Tag Value**

A **Tag Namespace** groups related defined tag keys.

A **Tag Key** states what information is being identified, and a **Tag Value** provides the actual information.

| Component | Example |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `owner` |
| Tag Value | `jump Server` |
| Complete Defined Tag | `amazontag.owner = jump Server` |

For another example:

```text
Application = Myntra
```

Here:

- **Application** is the Tag Key.
- **Myntra** is the Tag Value.

The practical exercises below use two tag keys:

- `owner` — Static value
- `environment` — Predefined list of values

A tag key is not restricted to these names. They are examples used for this lab.

---

## Part A — Create a Tag Namespace

For this exercise, the tag namespace is created in the **root compartment**, so the defined tags can be managed centrally and used with resources in other compartments, provided the required permissions are available.

Creating the namespace in the root compartment is the practice followed in this lab.

**Step 1 — Open the Navigation Menu**

Sign in to the OCI Console.

Click the **Navigation Menu (☰)**, also called the Burger Menu, in the upper-left corner.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-1.png" alt="OCI Navigation Menu" width="900">
</p>

**Step 2 — Select Governance & Administration**

From the Navigation Menu, select **Governance & Administration**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-2.png" alt="Governance and Administration" width="900">
</p>

**Step 3 — Open Tag Namespaces**

Under **Tenancy Management**, select **Tag Namespaces**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-3.png" alt="Tag Namespaces Menu" width="900">
</p>

**Step 4 — Select the Root Compartment**

On the Tag Namespaces page, select the root compartment:

```text
OCILEO65 (root)
```

This ensures that the tag namespace is created at the root-compartment level.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-4.png" alt="Select Root Compartment" width="900">
</p>

**Step 5 — Click Create Tag Namespace**

Click **Create Tag Namespace** to begin creating a new namespace.

The existing **Oracle-Tags** namespace is an OCI-provided system namespace.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-5.png" alt="Create Tag Namespace" width="900">
</p>

**Step 6 — Enter the Namespace Details**

A new window opens where the required information must be entered.

For this lab, use the following details:

| Parameter | Value |
| --- | --- |
| Compartment | Root compartment |
| Namespace Name | `amazontag` |
| Description | `Services` |

The namespace name is written in lowercase and without spaces.

Using lowercase is the naming convention followed in this exercise.

Tag namespaces may be named according to an application, project or organizational requirement.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-6.png" alt="Tag Namespace Creation Form" width="900">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-7.png" alt="Enter Namespace Name and Description" width="900">
</p>

**Step 7 — Create the Namespace**

After filling in the required information, click **Create**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-8.png" alt="Create Namespace Button" width="900">
</p>

The following screenshot shows the created namespace.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-9.png" alt="Namespace Creation Confirmation" width="900">
</p>

**Step 8 — Verify the Namespace**

The newly created namespace, `amazontag`, appears in the Tag Namespaces list with **Active** status.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-10.png" alt="Created amazontag Namespace" width="900">
</p>

---

## Part B — Create the Owner Tag Key (Static Value)

The next step is to create a **Tag Key** inside the namespace.

A Tag Key identifies the type of information that will be stored against a resource.

For this example, the Tag Key is:

```text
owner
```

The `owner` Tag Key uses a **Static Value**, allowing the user to enter the required value while assigning the tag.

The same key could also be configured using a predefined list in a different setup.

**Step 1 — Open the Created Namespace**

From the Tag Namespaces page, select the previously created namespace:

```text
amazontag
```

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-11.png" alt="Open amazontag Namespace" width="900">
</p>

**Step 2 — Create a Tag Key Definition**

Inside the namespace, click:

```text
Create Tag Key Definition
```

This option allows a new Tag Key to be created under the selected namespace.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-12.png" alt="Create Tag Key Definition" width="900">
</p>

**Step 3 — Fill in the Tag Key Details**

Enter the required information in the Create Tag Key Definition form.

For this example:

| Parameter | Value |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `owner` |
| Value Type | Static Value |

Enable the **Cost-tracking** option when the tag is intended for cost reporting and the option is available.

Cost-tracking tags can be used to filter cost and usage reports.

Simply assigning a tag to a resource does not automatically calculate or display its cost. Cost reporting must also be configured and viewed through the appropriate OCI reporting service.

Select **Static Value** as the value type.

This allows the user to enter a value manually when assigning the tag to a resource.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-13.png" alt="Static Tag Definition and Cost Tracking" width="900">
</p>

**Step 4 — Create and Verify the Tag Key**

Click **Create**.

The newly created `owner` Tag Key appears under the `amazontag` namespace.

Verify that:

- Tag Key: `owner`
- Value Type: `String`
- Status: `Active`

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-14.png" alt="Created Owner Tag Key" width="900">
</p>

The defined static tag is now ready to be assigned to an OCI resource.

---

## Part C — Assign the Static Tag to a Compute Instance

In this example, the defined tag will be assigned to an existing OCI Compute Instance.

The instance used in this lab is:

```text
hub_server1
```

The tag details are:

| Component | Value |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `owner` |
| Tag Value | `jump Server` |

The complete defined tag is:

```text
amazontag.owner = jump Server
```

**Step 1 — Open the Compute Instance**

Navigate to:

```text
Navigation Menu → Compute → Instances
```

Select the appropriate compartment and open the instance:

```text
hub_server1
```

The instance details page opens.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag.png" alt="Compute Instance Details Page" width="900">
</p>


**Step 2 — Open the Tags Section**

On the `hub_server1` instance details page, locate and click the **Tags** tab in the top navigation bar.

This opens the Tags section, where existing tags can be viewed and new tags can be added.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag.png" alt="Select the Tags tab on the hub_server1 instance details page" width="900">
</p>


**Step 3 — Click Add**

Inside the Tags section, click **Add**.

This opens the Add Tags window.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-1.png" alt="Add Tag to Compute Instance" width="900">
</p>

**Step 4 — Select the Namespace**

In the Add Tags window, open the Namespace dropdown.

Select:

```text
amazontag
```

Do not choose **None (freeform tag)**, because this exercise uses a defined tag.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-3.png" alt="Select amazontag Namespace" width="900">
</p>

**Step 5 — Select the Tag Key**

Under the **Key** field, select:

```text
owner
```

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-4.png" alt="Select Owner Tag Key" width="900">
</p>

**Step 6 — Enter the Tag Value**

In the Value field, enter:

```text
jump Server
```

Since the `owner` Tag Key was configured using a static value, the value can be entered manually.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-5.png" alt="Enter Static Tag Value" width="900">
</p>

**Step 7 — Add the Tag**

Verify the following details:

```text
Namespace : amazontag
Key       : owner
Value     : jump Server
```

Click **Add Tags**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-6.png" alt="Apply Static Tag to Instance" width="900">
</p>

**Step 8 — Verify the Assigned Tag**

After the tag has been added successfully, the Tags section displays the assigned tag.

The following information can be verified:

| Field | Value |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `owner` |
| Tag Value | `jump Server` |
| Type | Defined |

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-7.png" alt="Static Tag Successfully Assigned" width="900">
</p>

The static defined tag has now been successfully assigned to the Compute Instance.

---

## Part D — Create the Environment Tag Key Using a List of Values

In the previous example, the `owner` Tag Key used a static value.

Now another Tag Key will be created under the same namespace.

The new Tag Key is:

```text
environment
```

Unlike the previous example, this Tag Key will use a **List of Values**.

The predefined values are:

```text
test
prod
dev
uat
```

This ensures that users select from a fixed list instead of entering different values manually.

**Step 1 — Create Another Tag Key**

Open the existing namespace:

```text
amazontag
```

Click **Create Tag Key Definition**.

Enter the new Tag Key name:

```text
environment
```

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-env.png" alt="Create Environment Tag Key" width="900">
</p>

**Step 2 — Configure the Environment Tag Key**

Enter the required information.

| Parameter | Value |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `environment` |
| Description | `Design` |
| Value Type | A List of Values |

Enter the following predefined values:

```text
test
prod
dev
uat
```

Set the cost-tracking option according to the cost-reporting requirement.

After completing the form, click **Create**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-env1.png" alt="Environment Tag Key with Predefined Values" width="900">
</p>

**Step 3 — Verify the Created Tag Key**

After creating the Tag Key, the namespace displays both defined Tag Keys.

| Tag Key | Value Type |
| --- | --- |
| `owner` | String |
| `environment` | List |

Both Tag Keys are shown with **Active** status.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-tag-env2.png" alt="Owner and Environment Tag Keys" width="900">
</p>

The environment Tag Key is now ready to be assigned to an OCI resource.

---

## Part E — Assign the Environment Tag to a Block Volume

In this exercise, the newly created environment Tag Key will be assigned to an existing Block Volume.

The Block Volume used in this lab is:

```text
server1_bv
```

The defined tag to be assigned is:

```text
amazontag.environment = test
```

**Step 1 — Open the Block Volume**

Navigate to the Block Volumes section in the OCI Console.

Select the appropriate compartment and open the required Block Volume:

```text
server1_bv
```

The Block Volume details page opens.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-8.png" alt="Block Volume Details Page" width="900">
</p>

**Step 2 — Open the Tags Section**

On the Block Volume details page, select the **Tags** tab.

Click **Add** to assign a new tag.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-9.png" alt="Add Tag to Block Volume" width="900">
</p>

**Step 3 — Select the Namespace, Key and Value**

The Add Tags window opens.

Select the following information:

```text
Namespace : amazontag
Key       : environment
Value     : test
```

Choose `amazontag` from the Namespace dropdown.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-10.png" alt="Select Environment Tag Namespace" width="900">
</p>

Now choose `environment` as the Tag Key.

Since the environment Tag Key uses a predefined list, choose:

```text
test
```

from the available values.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-11.png" alt="Select Environment and Test Value" width="900">
</p>

**Step 4 — Add the Tag**

After selecting the required values, click **Add Tags**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-11.png" alt="Apply Environment Tag to Block Volume" width="900">
</p>

**Step 5 — Verify the Assigned Tag**

After the tag has been successfully added, the Tags section of the Block Volume displays the assigned tag.

Verify the following details:

| Field | Value |
| --- | --- |
| Namespace | `amazontag` |
| Tag Key | `environment` |
| Tag Value | `test` |
| Type | Defined |

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-assign-tag-12.png" alt="Environment Tag Successfully Assigned to Block Volume" width="900">
</p>

The environment Tag Key with a predefined list of values has now been successfully assigned to the Block Volume.

---

## Result

The two practical exercises demonstrate the difference between defined tags using static values and those using predefined lists.

| Resource | Namespace | Tag Key | Tag Value | Value Type |
| --- | --- | --- | --- | --- |
| Compute Instance `hub_server1` | `amazontag` | `owner` | `jump Server` | Static / String |
| Block Volume `server1_bv` | `amazontag` | `environment` | `test` | List |

**Static Value**

In the first example, the user manually enters the required value while assigning the tag.

```text
amazontag.owner = jump Server
```

**List of Values**

In the second example, the user selects a value from a predefined list.

```text
amazontag.environment = test
```

This approach helps maintain consistency across different resources and environments.

**Cost Tracking**

Defined tags can also support cost monitoring when the cost-tracking option is appropriately configured.

For example, resources belonging to the same application can be identified using a common tag so their costs can be grouped and analyzed together.

**Important Note**

`Oracle-Tags.CreatedBy` and `Oracle-Tags.CreatedOn` shown on OCI resource details pages are system-defined tags added by OCI.

They are different from the custom `amazontag` namespace created in this exercise.

**Conclusion**

Tags are useful for organizing, identifying and monitoring OCI resources.

They can be assigned when resources are created or added later to existing resources.

Defined tags provide a consistent method of identifying resources using a namespace, Tag Key and Tag Value.

The static-value approach allows users to enter their own values, while the predefined-list approach helps maintain uniformity.

When cost tracking is enabled and the appropriate reporting features are used, tags can also help analyze cloud costs across applications, resources and environments.