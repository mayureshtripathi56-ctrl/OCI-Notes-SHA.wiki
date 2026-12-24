# OCI Announcements

Oracle Cloud Infrastructure (OCI) uses **Announcements** to inform customers about planned maintenance, service disruptions, operational changes and actions they may need to take. For example, a maintenance notice can tell an administrator which resources are affected and when to prepare for an interruption.

Use **Announcements** to check notices relevant to your tenancy. Use the **Health Dashboard** to check the status of a service in a region.

## View announcements and service health

**Step 1 — Open Announcements**

Select the **bell icon** in the upper-right corner of the OCI Console. Open **Announcements** from the menu.

<p align="center">
  <img width="900" alt="Bell icon in the OCI Console header" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-1.webp">
</p>

**Step 2 — Review the overview**

Check the compartment under **List scope** and the time period above **Highlights**. The example shows zero notices under **Required action**, **Scheduled maintenance** and **Others** for the selected view.

<p align="center">
  <img width="900" alt="Announcement highlights for ComputeandStorage over the last seven days" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-2.webp">
</p>

**Step 3 — Open the Health Dashboard**

Select **View health dashboard** below the service status summary.

<p align="center">
  <img width="900" alt="View health dashboard link on the Overview page" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-3.webp">
</p>

**Step 4 — Read the service status**

On **Live Status**, select a geographical area. Find the service in the left column and follow its row to the relevant region. A green check indicates normal operation. A dash indicates that the service is unavailable in that region and does not by itself indicate an outage.

In this example, the green check beside **Networking** shows normal operation in **Canada Southeast (Montreal)**.

<p align="center">
  <img width="400" alt="Networking status in the Montreal region" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-4.webp">
</p>

**Step 5 — Open the incident history**

Select **History** beside **Live Status** to review previous incidents. The full dashboard below shows how services and regions are arranged.

<p align="center">
  <img width="900" alt="History tab above the regional service status table" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-5.webp">
</p>

**Step 6 — Find a previous event**

Filter **Previous Events** by **Regions**, **Services** and date range. For example, to investigate an earlier interruption in Ashburn, select **US East (Ashburn)** and the period when it occurred. Select **View More** to read the event details and recovery updates.

<p align="center">
  <img width="900" alt="Previous events with region, service and date controls" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-6.webp">
</p>

## Create an announcement subscription

An **announcement subscription** determines which Oracle notices go to an OCI Notifications topic. The **topic** then forwards those notices to its subscribed destinations, such as a team email address.

**Step 1 — Open Subscriptions**

Return to the **Announcements** overview and select **Subscriptions** in the left menu.

<p align="center">
  <img width="900" alt="Subscriptions in the Announcements menu" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-7.webp">
</p>

**Step 2 — Select the root compartment**

Under **Applied filters**, select the current compartment, shown here as `ComputeandStorage`. Change it to the tenancy name followed by **(root)**.

> **For a central operations team, prefer the root compartment and select All announcements.** Root gives administrators a central place to manage the subscription across teams. **All announcements** sends notices affecting the entire tenancy, including those outside a single team's area of responsibility.
>
> A child compartment such as `ComputeandStorage` can hold a team’s subscription. Its location alone does not limit delivery to Compute and Storage or grant access to services. To receive only notices about specific services or compartments, use filters.

<p align="center">
  <img width="900" alt="Current compartment filter before switching to root" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-8.webp">
</p>

**Step 3 — Start the subscription**

Confirm that **Applied filters** shows `OCILEO65 (root)` in this example. Select **Create announcement subscription**.

<p align="center">
  <img width="900" alt="Root compartment selected above Create announcement subscription" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-9.webp">
</p>

**Step 4 — Enter the details and choose coverage**

Enter a descriptive **Name**, add a **Description** and verify the **Compartment** on the form.

<p align="center">
  <img width="900" alt="Name and description fields on the creation form" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-10.webp">
</p>

| Setting | Example value |
| --- | --- |
| Name | `Server_Status` |
| Description | Status of Server |
| Compartment | `OCILEO65 (root)` |
| Subscription type | **All announcements** |
| Time zone | UTC+00:00 |

Choose **All announcements** to receive every notice affecting the tenancy. Choose **Selected announcements only** if the team needs a filtered set. The name `Server_Status` is a label. It does not restrict notices to one server or monitor its uptime.

<p align="center">
  <img width="900" alt="Completed form with root and All announcements selected" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-11.webp">
</p>

**Step 5 — Connect the Notifications topic**

Under **Notifications topic**, choose **Use existing topic**. Select `OCILEO65 (root)` as the **Topic compartment** and `Instancealerts` as the **Topic**.

This example uses a topic prepared under **Notifications → Topics** so the administrator can check the recipients before connecting it. OCI also supports **Create new topic** on this form.

<p align="center">
  <img width="900" alt="Existing topic Instancealerts in the root compartment" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-12.webp">
</p>

Review the settings and select **Create**.

<p align="center">
  <img width="900" alt="Create button at the bottom of the form" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-13.webp">
</p>

**Step 6 — Verify the subscription**

On **Details**, confirm that `Server_Status` is **Active**, the compartment is **root** and the topic is `Instancealerts`. Open the topic and check that the intended email subscription is confirmed. The announcement subscription’s **Active** status alone does not confirm email delivery.

<p align="center">
  <img width="900" alt="Active Server_Status subscription and linked Notifications topic" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-14.webp">
</p>

## Filter announcements by type

A **filter group** defines which notices reach a topic. You can set up filters during creation with **Selected announcements only**, or add them later from the subscription’s **Filter groups** tab.

> **Keep the central subscription unfiltered if it must receive every announcement.** Adding the first filter group narrows delivery. Use a separate subscription for a team that needs only selected notices.

**Step 1 — Open Filter groups**

Open the subscription you want to narrow. Select **Filter groups** beside **Details**, then select **Add filter group**. The example starts with an empty list.

<p align="center">
  <img width="900" alt="Add filter group button above the empty list" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-15.webp">
</p>

**Step 2 — Name the group**

Enter a group name and select **Add filter**. The screenshot uses `ABC`. A name such as `Required_Action` makes the purpose clearer for other administrators.

<p align="center">
  <img width="900" alt="Filter group ABC with Add filter highlighted" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-16.webp">
</p>

**Step 3 — Choose the filter type**

Open **Type** and select **Announcement type**. Other available criteria include **Compartment**, **Platform**, **Region**, **Resource OCID** and **Service**.

<p align="center">
  <img width="900" alt="Announcement type in the list of available filters" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-17.webp">
</p>

**Step 4 — Select the values and save**

Open **Value**. The screenshot shows the available choices before selection. For example, select **Required action** to receive notices that require a response. To include urgent maintenance notices as well, also select **Emergency maintenance**.

<p align="center">
  <img width="900" alt="Announcement type values and Save changes button" src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/announcements/oci-18.webp">
</p>

Select **Save changes** to save the filter. Back in **Add filter group**, review the criteria and select **Save changes** again. Verify that the group and its selected values appear under **Filter groups**.










