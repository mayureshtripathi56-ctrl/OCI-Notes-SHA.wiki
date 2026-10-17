# Virtual Cloud Network (VCN) — Creation Using the VCN Wizard

A **Virtual Cloud Network (VCN)** is a virtual network service created in Oracle Cloud Infrastructure (OCI) for networking. An IP address range, expressed as a **CIDR block**, is assigned to the VCN and divided into **public** and **private subnets** where servers are deployed.

Servers created in a public subnet have **private and public IP addresses**, with public IP addresses used for internet access. Servers created in a private subnet use **private IP addresses** to communicate within the network and can host backend applications and data in a more private, secure environment.

<p align="center">
  <a href="https://github.com/user-attachments/assets/a114810f-7999-4db1-ad16-f72c77e34725">
    <img
      src="https://github.com/user-attachments/assets/a114810f-7999-4db1-ad16-f72c77e34725"
      alt="VCN layout — Public subnet 10.0.0.0/24 and Private subnet 10.0.1.0/24"
      width="634"
    />
  </a>
</p>
<p align="center"><em>Figure 1 — Typical VCN layout illustrating the VCN, public subnet, private subnet and servers.</em></p>

For this lab, the **VCN Wizard** is used because it automates the creation of the VCN and its related network components.

**Step 1 — Open the navigation menu**

Sign in to the OCI Console and click the **Navigation menu (☰)** in the upper-left corner.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/01-open-navigation-menu.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/01-open-navigation-menu.png" alt="Open OCI navigation menu" width="940"></a>
</p>
<p align="center"><em>Step 1 — OCI navigation menu.</em></p>

**Step 2 — Open Networking**

From the navigation menu, select **Networking**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/02-select-networking.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/02-select-networking.png" alt="Select Networking" width="475"></a>
</p>
<p align="center"><em>Step 2 — Networking service.</em></p>

**Step 3 — Open Virtual cloud networks**

Under Networking, click **Virtual cloud networks**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/03-select-virtual-cloud-networks.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/03-select-virtual-cloud-networks.png" alt="Select Virtual cloud networks" width="820"></a>
</p>
<p align="center"><em>Step 3 — Virtual cloud networks option.</em></p>

**Step 4 — Select the appropriate compartment**

Choose the **network compartment** in which the VCN will be created, as shown below.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04-select-network-compartment.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04-select-network-compartment.png" alt="Select the network compartment" width="950"></a>
</p>
<p align="center"><em>Step 4 — Selecting the network compartment.</em></p>

For organizing network services, a parent compartment such as a **hub compartment** can be created, with a **network compartment** as its child. The following screenshots illustrate this hierarchy used in the lab.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04a-parent-hub-compartment.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04a-parent-hub-compartment.png" alt="Parent hub compartment" width="950"></a>
</p>
<p align="center"><em>Step 4a — Parent hub compartment.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04b-network-child-compartment.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/04b-network-child-compartment.png" alt="Network child compartment" width="820"></a>
</p>
<p align="center"><em>Step 4b — Child network compartment.</em></p>

**Step 5 — Start the VCN Wizard**

On the Virtual Cloud Networks page, open **Actions** and select **Start VCN Wizard**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/05-start-vcn-wizard.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/05-start-vcn-wizard.png" alt="Launch Start VCN Wizard from Actions" width="475"></a>
</p>
<p align="center"><em>Step 5 — Start VCN Wizard.</em></p>

**Step 6 — Choose the connection type**

Select **Create VCN with Internet Connectivity**, then click **Start VCN Wizard**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/06-create-vcn-with-internet-connectivity.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/06-create-vcn-with-internet-connectivity.png" alt="Choose Create VCN with Internet Connectivity" width="950"></a>
</p>
<p align="center"><em>Step 6 — Connection type selection.</em></p>

The wizard provides two options:

- **Create VCN with Internet Connectivity:** Choose this option when internet connectivity is required.
- **Add Internet Connectivity and Site-to-Site VPN to a VCN:** Organizations may choose this option when they do not need direct internet-based access to their internal network and prefer VPN connectivity.

**Step 7 — Open the configuration page**

The VCN configuration page appears, as shown below.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/07-vcn-configuration-screen.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/07-vcn-configuration-screen.png" alt="VCN Wizard configuration screen" width="700"></a>
</p>
<p align="center"><em>Step 7 — VCN Wizard configuration page.</em></p>

**Step 8 — Enter basic information**

Under **Basic information**, enter the VCN name as **`hub_vcn`** (or **`hub_network`**, according to the naming convention) and choose the network compartment.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/08-vcn-basic-information.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/08-vcn-basic-information.png" alt="Enter VCN name and compartment" width="950"></a>
</p>
<p align="center"><em>Step 8 — VCN name and compartment.</em></p>

**Step 9 — Specify the VCN CIDR block**

Enter the **IPv4 CIDR block** based on the client or network requirement. In this lab, the VCN CIDR block is **`10.0.0.0/16`**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/09-vcn-ipv4-cidr.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/09-vcn-ipv4-cidr.png" alt="Enter the VCN IPv4 CIDR block" width="950"></a>
</p>
<p align="center"><em>Step 9 — VCN IPv4 CIDR block.</em></p>

**Step 10 — Configure the subnet CIDR blocks**

Keep the **IPv6 and DNS settings** as shown in the screenshot, and specify the public and private subnet CIDR blocks according to the requirement:

- **Public subnet:** `10.0.0.0/24`
- **Private subnet:** `10.0.1.0/24`

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/10-public-private-subnet-cidrs.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/10-public-private-subnet-cidrs.png" alt="Configure public and private subnet CIDR blocks" width="950"></a>
</p>
<p align="center"><em>Step 10 — Public and private subnet CIDR blocks.</em></p>

**Step 11 — Proceed to the next page**

Leave the **Tags** section as shown, without making changes for this lab, and click **Next**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/11-tags-and-next.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/11-tags-and-next.png" alt="Keep tag settings and select Next" width="950"></a>
</p>
<p align="center"><em>Step 11 — Tags section and Next button.</em></p>

**Step 12 — Review the VCN configuration**

Review the information entered in the previous steps. The following screenshots show the VCN details and the CIDR blocks for both subnets.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12-review-vcn-information.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12-review-vcn-information.png" alt="Review VCN name, compartment and CIDR" width="950"></a>
</p>
<p align="center"><em>Step 12a — Review VCN name, network compartment and VCN CIDR.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12a-review-public-subnet.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12a-review-public-subnet.png" alt="Review public subnet details" width="600"></a>
</p>
<p align="center"><em>Step 12b — Review the public subnet CIDR.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12b-review-private-subnet.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/12b-review-private-subnet.png" alt="Review private subnet details" width="600"></a>
</p>
<p align="center"><em>Step 12c — Review the private subnet CIDR.</em></p>

For this introductory lab, the remaining security list and route table details can be left as displayed.

**Step 13 — Create the VCN**

After reviewing the configuration, click **Create**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/13-create-vcn.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/13-create-vcn.png" alt="Select Create after reviewing the configuration" width="950"></a>
</p>
<p align="center"><em>Step 13 — Create the VCN.</em></p>

**Step 14 — View the created VCN**

When the creation process finishes, click **View VCN**.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/14-view-created-vcn.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/14-view-created-vcn.png" alt="Select View VCN after successful creation" width="950"></a>
</p>
<p align="center"><em>Step 14 — View VCN after creation.</em></p>

**Step 15 — Verify the VCN and subnets**

Review the VCN information, the assigned CIDR block and the public/private subnets in the newly created VCN.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15a-created-vcn-information.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15a-created-vcn-information.png" alt="VCN information after creation" width="950"></a>
</p>
<p align="center"><em>Step 15a — Created VCN details.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15b-created-vcn-ip-address-range.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15b-created-vcn-ip-address-range.png" alt="VCN CIDR block and IP address range" width="950"></a>
</p>
<p align="center"><em>Step 15b — VCN CIDR block and associated IP address range.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15c-created-public-private-subnets.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15c-created-public-private-subnets.png" alt="Public and private subnet details" width="950"></a>
</p>
<p align="center"><em>Step 15c — Public and private subnets.</em></p>

To locate the created VCN from the **Virtual Cloud Networks** page, select the correct **network compartment** in the compartment filter.

<p align="center">
  <a href="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15d-view-vcn-in-compartment.png"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-iam-policy/15d-view-vcn-in-compartment.png" alt="Locate the VCN using its compartment filter" width="950"></a>
</p>
<p align="center"><em>Step 15d — The created VCN displayed under its network compartment.</em></p>
