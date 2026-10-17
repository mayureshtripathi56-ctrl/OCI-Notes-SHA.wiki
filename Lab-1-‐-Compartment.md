# **OCI Compartments**

## Overview

An **OCI compartment** is a logical container used to **organize, manage, and control access to OCI resources**.

In simple terms, compartments provide **logical separation of resources**, helping avoid mixing and confusion.

> **Getting started:** Creating compartments is one of the first administrative tasks when organizing resources within an OCI tenancy.

**Pictorial Example**

![OCI Compartments Pictorial Example](https://github.com/user-attachments/assets/e0153c2a-835c-4954-891d-2727995a24ba)

**Why Compartments Are Used**

- Organize resources according to **teams, applications, projects, or business units**.
- Segregate resources according to organizational preferences, helping avoid mixing and confusion.
- Enable administrators to **restrict access and grant appropriate permissions through IAM policies**.
- Help protect the tenancy by limiting unnecessary access to resources.
- Improve governance, resource management, and tracking of usage, budgets, and costs.

> **Key Point:** Compartments are **logical rather than physical boundaries**. Access is controlled through **IAM policies**.

## Compartment Hierarchy and Access Control

OCI supports **parent and child compartments**, with up to **six nested levels below the root compartment**—or **seven levels when the root is counted**.

| Level | Position |
| --- | --- |
| 1 | Tenancy / Root compartment |
| 2 | Compartment directly under root |
| 3 | Child compartment under Level 2 |
| 4 | Child compartment under Level 3 |
| 5 | Child compartment under Level 4 |
| 6 | Child compartment under Level 5 |
| 7 | Child compartment under Level 6 |

A compartment can be both a **child of its parent** and a **parent to another compartment**.


<p align="center">
  <img src="https://github.com/user-attachments/assets/2154ea3d-8524-4650-9188-27622f38d189"
       alt="OCI Compartment Hierarchy"
       width="800">
</p>
<p align="center">
  <em>Figure: OCI Compartment Hierarchy — Root, Parent and Child Compartments</em>
</p>

**Compartments and IAM**

IAM policies define **who can perform which actions on which resources, and in which compartment**.

Example:

```text
Allow group Developers to manage instance-family in compartment Development
```

This policy allows the **Developers** group to manage resources covered by **instance-family** in the **Development** compartment.

Permissions granted for a parent compartment also apply to its descendants through **policy inheritance**. Consider this when designing the hierarchy and assigning access.

## How to Create a Compartment in OCI

**Step 1: Open the Navigation Menu**

In the OCI Console, click the **Navigation Menu (☰)**, also called the **Burger Menu**, in the upper-left corner.

![Open the OCI navigation menu](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-1.png)

**Step 2: Select Identity & Security**

From the navigation menu, select **Identity & Security**.

![Select Identity & Security](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-2.png)

**Step 3: Open Compartments**

Under **Identity**, select **Compartments**.

![Select Compartments under Identity](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-3.png)

**Step 4: Open the Creation Form**

On the **Compartments** page, click **Create compartment**.

![Open the compartment creation form](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/e7df5c845704cc09b90db03a2c33bb4105ecff0e/step-4.png)

**Step 5: Enter Details and Select the Parent**

Complete the following fields:

| Field | What to enter |
| --- | --- |
| **Name** | A descriptive name for the new compartment. |
| **Description** | A brief explanation of its purpose. |
| **Parent compartment** | The root compartment or an existing compartment under which it should be created. |

Select the **root compartment** to create a compartment directly under the tenancy, or an **existing compartment** to create a child compartment.


![Enter compartment details and choose the parent](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-5-corrected.png)

**Step 6: Review and Create**

Ensure the **Name** and **Description** are filled and the intended **Parent compartment** is selected. Click **Create compartment**.

![Review the form and select Create compartment](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/step-6-corrected.png)

**Verification:** Locate the new compartment under the selected parent and confirm its status is **Active**.

**Quick Reference:** Navigation Menu → Identity & Security → Compartments → Create compartment → Enter details and select parent → Create → Verify.
