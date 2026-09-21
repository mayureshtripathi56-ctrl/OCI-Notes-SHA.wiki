<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI Compartments</h1><h2>Overview</h2><p>An <strong>OCI Compartment</strong> is a <strong>logical container used to organize, manage, and control access to Oracle Cloud Infrastructure resources</strong>.</p><p>Compartments help structure cloud environments according to <strong>teams, applications, business units, environments, or projects</strong>.</p><blockquote><p><strong>Simple concept:</strong><br><strong>Tenancy = Organization's building</strong><br><strong>Compartment = Room/department inside the building</strong><br><strong>Resources = Assets kept inside the room</strong></p></blockquote><hr><h2>Why Compartments Are Used</h2><p>Compartments provide a structured way to:</p><ul><li><p>Organize OCI resources</p></li><li><p>Separate <strong>Development, Testing and Production</strong> environments</p></li><li><p>Apply <strong>IAM access-control policies</strong></p></li><li><p>Separate resources by application, team or business unit</p></li><li><p>Improve governance and resource management</p></li><li><p>Track usage, budgets and costs more effectively</p></li></ul><p>Compartments are <strong>logical rather than physical boundaries</strong>.</p><hr><h2>Compartment Hierarchy</h2><p>OCI supports <strong>parent and child compartments</strong>, allowing organizations to create a structured hierarchy.</p><p>Oracle supports <strong>six nested compartment levels below the tenancy/root compartment</strong>.</p><p>Therefore:</p><pre><code class="language-text">Level 1 → Root Compartment / Tenancy
   │
Level 2 → Compartment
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
</code></pre><h3>Maximum Hierarchy</h3><p><strong>6 nested levels below Root + Root Compartment = 7 hierarchy levels in total</strong></p><hr><h2>Practical Enterprise Example</h2><pre><code class="language-text">ABC COMPANY TENANCY
│
├── Network
│   ├── VCN
│   └── Load Balancer
│
├── Development
│   ├── Compute Instance
│   ├── Block Volume
│   └── Database
│
├── Testing
│   ├── Test VM
│   └── Test Database
│
└── Production
    ├── Web
    │   └── Application Servers
    │
    └── Database
        └── Production Database
</code></pre><p>This structure allows an organization to separate resources according to their <strong>purpose and environment</strong>.</p><hr><h2>Compartments and IAM</h2><p>One of the most important uses of compartments is <strong>access control</strong>.</p><p>OCI IAM policies define:</p><blockquote><p><strong>Who can perform what action on which resources and in which compartment.</strong></p></blockquote><p>Example:</p><pre><code class="language-text">Allow group Developers to manage instance-family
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
Regional Scope | Compartments are tenancy-wide and available across subscribed OCI regions
Organization | Can separate Dev, Test, Prod, teams, applications or business units

<hr><h2>Easy Memory Model</h2><pre><code class="language-text">Oracle Cloud  → City
Tenancy       → Building
Compartment   → Room / Department
Resource      → Asset inside the room
Group         → Team
IAM Policy    → Access Rule
</code></pre><hr><h2>Key Takeaway</h2><blockquote><p><strong>OCI Compartments provide a logical hierarchy for organizing cloud resources and applying access control, governance and cost-management policies within a tenancy.</strong></p></blockquote><h3>Interview Definition</h3><p><strong>An OCI Compartment is a logical container within a tenancy used to organize cloud resources and control access to those resources through IAM policies.</strong></p></body></html><!--EndFragment-->
</body>
</html>

<img width="1448" height="1086" alt="ChatGPT Image Sep 21, 2026, 10_21_24 AM" src="https://github.com/user-attachments/assets/33cbc96b-6668-43c1-8fa6-d82cbe17a7ed" />

# How to create a Compartment

## a) Click on Burger Menu.

<img width="2720" height="1347" alt="image" src="https://github.com/user-attachments/assets/18baef53-32af-4940-8fba-95189ad0ecba" />

## b) Click on **Identity & Security**

<img width="2723" height="1285" alt="image" src="https://github.com/user-attachments/assets/75e64265-4fbb-46c5-b0fb-01b51feaffaa" />

## c) Click on **Compartments**

<img width="2701" height="1162" alt="image" src="https://github.com/user-attachments/assets/bbad8d5c-1559-456b-8821-c704066ec85e" />

## d) Click on **Create compartment**

<img width="2723" height="1405" alt="image" src="https://github.com/user-attachments/assets/2f8c8473-f677-4f84-9e2f-cd7cd5f3e047" />

## e) Fill the details accordingly

<img width="1750" height="927" alt="image" src="https://github.com/user-attachments/assets/e52b23b5-f20b-4a75-abe2-cd3a2b8edec4" />

## f) Finally Click on ******Create compartment****** to create a new compartment

<img width="2646" height="1479" alt="image" src="https://github.com/user-attachments/assets/c6530280-9eea-41d8-bd36-35958220c19d" />

# How to Create a Compartment in OCI

This section demonstrates the step-by-step process for creating a **Compartment in Oracle Cloud Infrastructure (OCI)**.

Compartments are used to logically organize cloud resources and help implement structured **access control, governance, and resource management** within an OCI tenancy.

---

## Step 1: Open the OCI Navigation Menu

From the OCI Console, click the **Navigation Menu (☰)** located in the upper-left corner.

<img width="2720" height="1347" alt="OCI Navigation Menu" src="https://github.com/user-attachments/assets/18baef53-32af-4940-8fba-95189ad0ecba" />

---

## Step 2: Navigate to Identity & Security

From the navigation menu, select **Identity & Security**.

This section contains OCI services related to:

* Identity and Access Management
* Compartments
* Users and Groups
* Policies
* Security-related configuration

<img width="2723" height="1285" alt="OCI Identity and Security Menu" src="https://github.com/user-attachments/assets/75e64265-4fbb-46c5-b0fb-01b51feaffaa" />

---

## Step 3: Open Compartments

Under **Identity & Security**, click **Compartments**.

The Compartments page displays the existing compartment hierarchy within the tenancy.

<img width="2701" height="1162" alt="OCI Compartments Page" src="https://github.com/user-attachments/assets/bbad8d5c-1559-456b-8821-c704066ec85e" />

---

## Step 4: Start Creating a New Compartment

Click **Create Compartment**.

This opens the compartment creation form.

<img width="2723" height="1405" alt="Create Compartment Option in OCI" src="https://github.com/user-attachments/assets/2f8c8473-f677-4f84-9e2f-cd7cd5f3e047" />

---

## Step 5: Enter the Compartment Details

Provide the required information for the new compartment.

### Name

Enter a meaningful and descriptive name for the compartment.

Example:

```text
Development
```

### Description

Add a short description explaining the purpose of the compartment.

Example:

```text
Compartment for development and testing resources.
```

### Parent Compartment

Select the appropriate **parent compartment**.

If the compartment is created directly under the tenancy, select the **Root Compartment**.

For a nested structure, select an existing compartment as the parent.

Example hierarchy:

```text
ABC Company Tenancy
        │
        └── Development
               │
               └── Application-Team
```

<img width="1750" height="927" alt="OCI Compartment Creation Form" src="https://github.com/user-attachments/assets/e52b23b5-f20b-4a75-abe2-cd3a2b8edec4" />

---

## Step 6: Create the Compartment

After reviewing the entered information, click **Create Compartment**.

OCI will create the new compartment under the selected parent compartment.

<img width="2646" height="1479" alt="Create Compartment Confirmation in OCI" src="https://github.com/user-attachments/assets/c6530280-9eea-41d8-bd36-35958220c19d" />

---

## Verification

After creation, confirm that the new compartment appears in the compartment hierarchy.

For example:

```text
Tenancy / Root Compartment
        │
        ├── Development
        ├── Testing
        └── Production
```

The compartment can now be used to organize OCI resources such as:

* Compute Instances
* VCNs
* Block Volumes
* Databases
* Object Storage
* Load Balancers

IAM policies can also be written to control which users or groups can access resources inside the compartment.

---

## Example IAM Policy

```text
Allow group Developers to manage instance-family
in compartment Development
```

### Meaning

The **Developers group** is allowed to manage compute-related resources within the **Development compartment**.

---

## Key Takeaway

> A well-designed OCI compartment structure helps improve resource organization, access control, governance, and operational management within a tenancy.

### Process Summary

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
Enter Name, Description & Parent
     ↓
Create Compartment
```


