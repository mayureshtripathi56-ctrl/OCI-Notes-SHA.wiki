# Creating an IAM Policy in OCI


An **Identity and Access Management (IAM) policy** is a human-readable statement that defines permissions within an OCI tenancy.

In simple terms, a policy answers four questions:

| Question | Policy component | Example |
|---|---|---|
| Who receives access? | Subject | `group Developers` |
| What level of access is granted? | Verb | `manage` |
| Which resources are covered? | Resource type | `instance-family` |
| Where does the permission apply? | Location | `compartment Development` |

> **Example:** `Allow group Developers to manage instance-family in compartment Development`

OCI policies grant permissions; access that has not been granted is implicitly denied. For secure environments, policies should follow the **principle of least privilege**. The primary function of a policy is to control users’ and groups’ access to OCI services and resources.

![Visual overview of OCI IAM policy statements](https://github.com/user-attachments/assets/419bfe67-b088-4233-ac83-61b73430a388)


**Before you begin**

Before creating the policy, ensure that:

- The required **group** already exists.
- The target **compartment** already exists.
- Your account has permission to create and manage policies.
- You know the resource type and minimum permission level required.


## Create and verify an IAM policy

**Step 1 — Open the Navigation Menu**

Sign in to the **OCI Console** and select the **Navigation menu (☰)** in the upper-left corner.

![Navigation menu highlighted in the OCI Console](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/01-navigation-menu.png)

*Figure 1 — OCI navigation menu.*


**Step 2 — Select Identity & Security**

From the navigation menu, select **Identity & Security** to open the identity-management options.

![Identity and Security navigation option highlighted](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/02-identity-and-security.png)

*Figure 2 — Identity & Security option.*


**Step 3 — Open Policies**

Under **Identity**, select **Policies**. The **Policies** page displays the policy objects in the currently selected compartment or scope.

![Policies link highlighted under Identity](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/03-policies-option.png)

*Figure 3 — Policies in the Identity section.*


**Step 4 — Select Create Policy**

On the **Policies** page, confirm that the intended compartment is selected, and then select **Create Policy**.

![Create Policy button on the Policies page](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/04-create-policy-button.png)

*Figure 4 — Create Policy button.*


**Step 5 — Complete the Policy Details**

Enter the following details in the **Create Policy** form:

- **Name:** Provide a unique, descriptive policy name. The name cannot be changed after the policy is created.
- **Description:** Describe the purpose of the policy and the permissions it grants.
- **Compartment:** Select the compartment in which the policy object will be created. Use the **root compartment** for a tenancy-wide policy.

![Fields required to create a new IAM policy](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/05-policy-form.png)

*Figure 5 — Policy name, description, and compartment fields.*


**Example shown in the lab:**

```text
Name: Useraccess
Description: Adhoc user access
Compartment: OCILEO65 (root)
```

![Completed OCI IAM policy details](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/06-policy-form-example.png)

*Figure 6 — Example of completed policy details.*


> **Policy location vs. permission scope:** The selected **Compartment** controls where the policy object is attached and who can administer it. The location in a statement, such as `in compartment Development` or `in tenancy`, defines where the permission applies.


**Step 6 — Open the Manual Policy Editor**

Under **Policy Builder**, select **Show manual editor**. This allows IAM policy statements to be entered directly rather than generated from a predefined template.

![Show manual editor button highlighted in OCI Policy Builder](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/07-show-manual-editor.png)

*Figure 7 — Show manual editor option.*


**Step 7 — Enter the Policy Statement**

Write the required statement in the manual editor. The general format is:

```text
Allow group <group-name> to <verb> <resource-type> in <location>
```

**Example from the screenshot:**

```text
Allow group practice1 to manage all-resources in tenancy
```

This statement grants the **practice1** group broad management permissions over OCI resources throughout the tenancy.

![Policy statement entered into the manual editor](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/08-enter-policy-statement.png)

*Figure 8 — Example tenancy-wide IAM statement.*


> **Security note:** `manage all-resources in tenancy` is a high-privilege grant. It is included here to demonstrate the policy syntax. In production environments, grant only the resource permissions and compartment access actually required.


**Step 8 — Create the Policy**

Review the policy details and statement for accuracy. Select **Create** to submit the policy.

![Create button highlighted on the OCI IAM policy form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/09-create-policy-action.png)

*Figure 9 — Create action at the bottom of the form.*


**Step 9 — Confirm Policy Creation**

After submission, open the policy details page and confirm that its status is **Active**. Review the **Policy Information** and **Statements** tabs to verify the attachment compartment and the statement that was saved.

![Policy details screen displaying Active status](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/c951451c7ede5efbfbb3e8198b8239f58408581f/images/oci-iam-policy/10-policy-active-confirmation.png)

*Figure 10 — Active policy details page.*


> **Result:** The IAM policy has been created. The permissions apply to members of the specified group, subject to OCI authorization behavior and propagation.


## Policy statement syntax

**General Format**

```text
Allow <subject> to <verb> <resource-type> in <location> where <conditions>
```

The `where` condition is optional.

**Syntax Breakdown**

| Component | Purpose | Example |
|---|---|---|
| `Allow` | Required keyword that grants access | `Allow` |
| Subject | Group, dynamic group, service, or other supported principal receiving access | `group Developers` |
| Verb | Permission level being granted | `manage` |
| Resource type | Individual resource, resource family, or all resources | `instance-family` |
| Location | Compartment or entire tenancy where access applies | `in compartment Development` |
| Condition | Optional restriction based on supported variables | `where request.region = 'BOM'` |

**Easy Memory Formula**

```text
Allow WHO to do WHAT on WHICH RESOURCE in WHICH LOCATION
```

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

- **Who?** `Developers`
- **What action?** `manage`
- **Which resources?** `instance-family`
- **Where?** `Development` compartment


## Policy permission levels

OCI uses four common policy verbs, arranged from the lowest to the highest level of access:

```text
inspect → read → use → manage
```

| Verb | General meaning | Typical use case |
|---|---|---|
| `inspect` | List resources with limited details | External or basic auditing |
| `read` | Includes `inspect` and allows viewing resource details | Internal auditing and monitoring |
| `use` | Includes `read` and permits working with existing resources; exact permissions depend on the service | Operators who use but should not fully administer resources |
| `manage` | Grants all supported permissions for the specified resource type | Administrators responsible for the resource lifecycle |

> Always choose the lowest verb that satisfies the business requirement.


## Policy examples

**Example 1 — Inspect Compute Instances**

```text
Allow group Auditors to inspect instances in compartment Production
```

The **Auditors** group can list compute instances in the **Production** compartment.

**Example 2 — Read Compute Instances**

```text
Allow group Auditors to read instances in compartment Production
```

The group can list the instances and view their available details.

**Example 3 — Use Compute Instances**

```text
Allow group Operators to use instances in compartment Production
```

The **Operators** group can perform supported operational actions on existing instances, subject to the permissions included by OCI for that resource type.

**Example 4 — Manage Compute Resources**

```text
Allow group Developers to manage instance-family in compartment Development
```

The **Developers** group can manage compute-related resources covered by `instance-family` in the **Development** compartment.

**Example 5 — Manage Block Storage**

```text
Allow group Developers to manage volume-family in compartment Development
```

The group can manage block volumes and related resources covered by `volume-family` in the compartment.

**Example 6 — Manage Networking Across the Tenancy**

```text
Allow group Network-Admins to manage virtual-network-family in tenancy
```

The **Network-Admins** group can manage supported networking resources throughout the tenancy.

**Example 7 — Read Object Storage Resources**

```text
Allow group Storage-Auditors to read object-family in compartment Production
```

The **Storage-Auditors** group receives read access to supported Object Storage resources in **Production**.

**Example 8 — Grant Permissions to Multiple Groups**

```text
Allow group Developers, DevOps to manage instance-family in compartment Development
```

Both groups receive the same compute-management permissions.

**Example 9 — Refer to a Group in a Secondary Identity Domain**

```text
Allow group 'Engineering-Domain'/'Developers' to manage instance-family in compartment Development
```

For a group in the **Default** identity domain, the domain name can be omitted:

```text
Allow group Developers to manage instance-family in compartment Development
```

For clarity—or when a name contains spaces—you can use the fully qualified format:

```text
Allow group 'Default'/'Practice 1' to manage instance-family in compartment Development
```

**Example 10 — Add an Optional Condition**

```text
Allow group Network-Admins to manage virtual-network-family in tenancy where request.region = 'BOM'
```

This condition limits the permission to requests made in the Mumbai region. OCI IAM uses the three-letter region key `BOM` for Mumbai in policy conditions.


## Troubleshooting and recommended practices

| Problem | What to check |
|---|---|
| Policy syntax or API error | Confirm the order: subject → verb → resource type → location |
| Group is not recognized | Verify the exact group name and identity domain |
| Compartment is not recognized | Verify the exact compartment name, path, or OCID |
| User still receives `NotAuthorizedOrNotFound` | Confirm group membership, policy scope, resource compartment, and regional propagation |
| Policy cannot be created | Confirm that your user has permission to manage policies in the selected attachment compartment |
| Permission is too broad | Replace `manage` or `all-resources` with a lower verb or narrower resource type |
| Statement copied from formatted text fails | Replace smart quotation marks with normal single quotes and recheck spacing |


**Recommended practices**

- Grant permissions to **groups**, not individual users.
- Follow the **principle of least privilege**.
- Prefer precise resource families instead of `all-resources` when possible.
- Use clear policy names and descriptions.
- Use separate statements for separate resource types or compartments.
- Review policies and group membership regularly.
- Test policies with a non-administrator account.


## Workflow and key takeaway

```text
OCI Console
   ↓
Navigation Menu
   ↓
Identity & Security
   ↓
Policies
   ↓
Create Policy
   ↓
Enter Name, Description and Attachment Compartment
   ↓
Show Manual Editor
   ↓
Enter Policy Statement
   ↓
 Create  
```

**Key takeaway**

> An OCI IAM policy is a set of allow statements that grants a subject a defined level of access to specific resource types within a tenancy or compartment. Effective policy design combines correct syntax, appropriate attachment, and least-privilege access.
