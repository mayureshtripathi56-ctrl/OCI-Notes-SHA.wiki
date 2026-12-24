# OCI Cost and Usage Reports

Oracle Cloud Infrastructure (OCI) cost reports show which resources a tenancy used, how much each resource consumed and what Oracle charged for that usage. For example, if storage costs increase, you can filter the report by compartment and compare the charges for individual volumes.

Oracle stores these files in an Oracle-managed Object Storage bucket. If you cannot list or download reports, ask your tenancy administrator to check your group’s cross-tenancy access to the reporting bucket.

## Find and download a report

**Step 1 — Open the navigation menu**

Sign in to the OCI Console and select the **☰** icon in the upper-left corner of the Home page.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Reports1.webp" width="900" alt="Navigation menu highlighted on the OCI Home page">
</p>

**Step 2 — Go to Cost and Usage Reports**

Select **Billing & Cost Management**. Under **Cost Management**, select **Cost and Usage Reports**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Reports2.webp" width="900" alt="Cost and Usage Reports highlighted under Cost Management">
</p>

**Step 3 — Identify the file**

Use **Search and Filter** to narrow the list. Files under `reports/cost-csv/` use Oracle’s own column names. Expand **FOCUS Reports** if you need the standard format used to compare costs across cloud providers. This example uses the Oracle format.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Reports3.webp" width="900" alt="Report list with creation times in UTC and compressed file sizes">
</p>

The third file in the list is the one opened in Excel below.

| Console column | Example | What it tells you |
| --- | --- | --- |
| **Name** | `0002000270900000-00001.csv.gz` | The filename identifies a compressed CSV file. |
| **Created** | 24 Dec 2026, 16:40:12 UTC | When OCI created the file. Check the timestamps inside it for the usage period. |
| **Size** | 1.16 KiB | How much space the compressed file occupies. |

**Step 4 — Download the selected report**

Open the **Actions (⋯)** menu at the far right of the same row. Select **Download report** and save the `.csv.gz` file.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Reports4.webp" width="900" alt="Download report highlighted in the third file’s Actions menu">
</p>

**Step 5 — Open the CSV in Excel**

Extract the `.gz` file to obtain the `.csv` file. In Excel, select **Data → From Text/CSV** and choose the extracted file. Import long identifiers as **Text** to preserve their digits. Widen the columns to read the full headings.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/Reports5.webp" width="900" alt="Excel showing six storage entries with charges in column R and currency in column T">
</p>

