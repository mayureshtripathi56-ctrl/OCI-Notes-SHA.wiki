# **OCI Compartments**

## Overview

An **OCI Compartment** is a **logical container used to organize, manage, and control access to Oracle Cloud Infrastructure resources**.

In layman terms, it can be understood as a **logical separation of services**.

Compartments help structure cloud environments according to **teams, applications, business units, environments, or projects**.

> **Important:** In an OCI tenancy, one of the first administrative tasks is to create compartments so that resources can be logically organized before deploying and managing services.

## Example

<img width="1491" height="1055" alt="OCI Compartments Pictorial Example" src="https://github.com/user-attachments/assets/e0153c2a-835c-4954-891d-2727995a24ba" />

## Why Compartments Are Used

Compartments provide a structured way to:

- Organize OCI resources
- **Segregate OCI services and resources according to organizational preferences, helping avoid mixing and confusion while allowing administrators to restrict access and provide appropriate permissions to users and groups**
- Help **protect the OCI tenancy** by limiting unnecessary access to resources and ensuring users receive only the permissions required for their roles
- Apply **IAM access-control policies**
- Separate resources by **application, team, project, or business unit**
- Improve governance and resource management
- Track usage, budgets, and costs more effectively

> **Key Point:** Compartments help maintain **logical separation of services and resources**, enforce **controlled access**, and strengthen the overall security and governance of the OCI tenancy.

Compartments are **logical rather than physical boundaries**.</p><hr><h2>Compartment Hierarchy</h2><p>OCI supports <strong>parent and child compartments</strong>, allowing organizations to create a structured hierarchy.</p><p>Oracle supports <strong>six nested compartment levels below the tenancy/root compartment</strong>.</p><p>Therefore:</p><pre><code class="language-text">Level 1 → Root Compartment / Tenancy
   │
Level 2 → Parent Compartment
   │
Level 3 → Child Compartment
   │
Level 4 → Child Compartment
   │
Level 5 → Child Compartment
   │
Level 6 → Child Compartment
   │
Level 7 → Child Compartment
</code></pre><h3>Maximum Hierarchy</h3><p><strong>6 nested levels below Root + Root Compartment = 7 hierarchy levels in total</strong>.</p><hr><h2>Compartments and IAM</h2><p>One of the most important uses of compartments is <strong>access control</strong>.</p><p>OCI IAM policies define:</p><blockquote><p><strong>Who can perform what action on which resources and in which compartment.</strong></p></blockquote><p>Example:</p><pre><code class="language-text">Allow group Developers to manage instance-family
in compartment Development
</code></pre><h3>Meaning</h3><p>The <strong>Developers group</strong> is allowed to manage compute-related resources within the <strong>Development compartment</strong>.</p><pre><code class="language-text">User
  ↓
Group
  ↓
IAM Policy
  ↓
Compartment
  ↓
Resources
</code></pre><p>Permissions granted at a parent compartment can also apply to its child compartments through <strong>policy inheritance</strong>, so compartment hierarchy should be designed carefully.</p><hr><h2>Important Characteristics</h2>
Feature | Description
-- | --
Logical Container | Organizes related OCI resources
Root Compartment | The tenancy itself acts as the highest-level/root compartment
Hierarchy | Supports parent and child compartments
Maximum Depth | 6 levels below root, giving 7 levels when root is counted
IAM Integration | Policies can control access to resources by compartment
Organization | Can separate Dev, Test, Prod, teams, applications or business units

</code></pre><hr><h2>Key Takeaway</h2><blockquote><p><strong>OCI Compartments provide a logical hierarchy for organizing cloud resources and applying access control, governance and cost-management policies within a tenancy.

# **How to Create a Compartment in OCI**


### Step 1: Open the Navigation Menu(Burger Menu)

In the OCI Console, click the **Burger Menu (☰)** in the upper-left corner.

![Open the OCI navigation menu](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-1.png)

### Step 2: Select Identity & Security

From the Burger menu, select **Identity & Security**.

![Select Identity & Security](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-2.png)

### Step 3: Open Compartments

Under **Identity**, select **Compartments**.

![Select Compartments under Identity](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-3.png)

### Step 4: Open the Creation Form

On the **Compartments** page, click **Create compartment**.

![Open the compartment creation form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-4.png)

### Step 5: Enter Details and Select the Parent

Complete the following fields:

| Field | What to enter |
| --- | --- |
| **Name** | A descriptive name for the new compartment. |
| **Description** | A brief explanation of the resources it will contain. |
| **Parent compartment** | The root compartment or an existing compartment under which it should be created. |

Select the **root compartment** to create a compartment directly under the tenancy, or select an **existing compartment** to create a child compartment.

![Enter compartment details and choose the parent](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-5.png)

### Step 6: Review and Create

Check the **Name**, **Description**, and **Parent compartment**, then click **Create compartment**.

Ensure both required fields are filled and the intended parent is selected before submitting.

![Review the form and select Create compartment](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-6.png)

**Verify:** After creation, locate the new compartment under the selected parent and confirm its status is **Active**.



## **Process Summary**

```text
OCI Console
     ↓
Navigation Menu
     ↓
Identity & Security
     ↓
Compartments
     ↓
Create Compartment
     ↓
Enter Name, Description & Parent Compartment
     ↓
Create Compartment
     
```
<img width="1536" height="1024" alt="OCI compartment hierarchy" src="https://github.com/user-attachments/assets/9208e6b2-8368-442a-a07f-e62f480bf708" />




</body>
</html>