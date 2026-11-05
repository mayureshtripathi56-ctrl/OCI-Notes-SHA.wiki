# OCI Cost Analysis — Service, Compartment and Tag

**Overview**

OCI Cost Analysis helps monitor and understand cloud spending using charts and cost tables. Costs can be analysed at **service**, **compartment**, and **tag** levels. This tutorial follows the OCI Console screenshots shown in the lab. All example amounts are in **SGD**, as displayed in the screenshots.

**Understanding the three types of cost analysis**

- **Service:** Find out which service, such as Compute, Block Storage or Virtual Cloud Network, has generated a cost.
- **Compartment:** Compare costs for resources in different compartments.
- **Tag:** Group costs based on a common tag, such as an application name, even when associated resources are spread across compartments.

---

**Step 1 — Open the OCI Navigation menu**

Sign in to the OCI Console and click the **Navigation menu (☰)** at the top-left corner.

![Navigation menu highlighted](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-01-navigation-verified.png)

*Navigation menu (☰).*

**Step 2 — Open Billing & Cost Management**

Scroll through the navigation menu and select **Billing & Cost Management**.

![Billing & Cost Management highlighted](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-02-billing-verified.png)

*Billing & Cost Management highlighted.*

**Step 3 — Select Cost Analysis**

Under **Cost Management**, select **Cost Analysis**.

![Cost Analysis link highlighted](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-03-cost-analysis-verified.png)

*Cost Analysis link shown in the menu.*

**Step 4 — Review the Cost Analysis page**

The page contains a **Reports** dropdown, date range, **Granularity**, **Show**, **Filters**, and **Grouping dimensions**. The results appear as a chart with a details table below it.

![Cost Analysis page and its main controls](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-04-overview-verified.png)

*Cost Analysis page and its main controls.*

**Step 5 — Choose a report**

Click the **Reports** dropdown. The visible system reports include **Costs by Service**, **Costs by Service and Description**, **Costs by Service and SKU (Part Number)**, **Costs by Service and Tag**, **Compute Costs by Compartment**, and **Monthly Costs**. For the first example, select **Costs by Service**.

![Available OCI cost reports](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-05-reports-verified.png)

*Available OCI cost reports.*

**Step 6 — Set the report parameters**

Choose the **Start date (UTC)** and **End date (UTC)**. Set **Granularity** to **Daily** to view day-wise costs, and **Show** to **Cost** to see expenses. **Add filter** narrows the result. **Grouping dimensions** changes how the report is organised. Click **Apply** after making a selection.

![Start date, end date, granularity, show and grouping controls](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-06-query-controls-verified.png)

*Start date, end date, granularity, show and grouping controls.*

---

**Part A — Service-level Cost Analysis**

**Step 7 — Select Service under Grouping dimensions**

Open **Grouping dimensions**, choose **Service**, then click **Apply**. This categorises spending by OCI service instead of displaying all services together.

![Service selected in Grouping dimensions](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-07-select-service-verified.png)

*Service selected in Grouping dimensions.*

**Step 8 — Check the service-level chart**

In the example for **November 1–5, 2026**, the chart shows a charge on **November 3, 2026**. The service legend contains **Compute**, **Block Storage**, **Telemetry**, and **Virtual Cloud Network**.

![Service-level daily cost chart](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-08-service-chart-verified.png)

*Service-level daily cost chart.*

**Step 9 — Check the service-level cost table**

Scroll to the details table. It shows the service-wise values for the selected period.

| Service | Displayed total (SGD) |
|---|---:|
| Compute | 0.07 |
| Block Storage | 0.00 |
| Telemetry | 0.00 |
| Virtual Cloud Network | 0.00 |
| **Total** | **0.07** |

For this example, **Compute** accounts for the displayed **SGD 0.07** cost.

![November service-wise cost table](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-09-service-table-verified.png)

*November service-wise cost table.*

**Step 10 — Change the reporting period to October 2026**

To review the previous month, set **Start date: October 1, 2026**, **End date: October 31, 2026**, **Granularity: Daily**, and **Show: Cost**, then select **Apply**.

![October date range and reporting options](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-10-oct-settings-verified.png)

*October date range and reporting options.*

**Step 11 — Read the October cost chart**

The October report shows charges on different dates with cost categories in its legend. **Cost to Date** for **October 1–31, 2026** is **SGD 2.75**. The visible coloured segments provide a more detailed service/product breakdown for the selected report settings.

![October 2026 cost chart showing SGD 2.75](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-11-oct-chart-verified.png)

*October 2026 cost chart showing SGD 2.75.*

**Step 12 — Read the October details table**

The daily breakdown includes **SGD 1.49 on October 22**, **SGD 0.26 on October 23**, and **SGD 0.91 on October 30**. The report total is **SGD 2.75**. Individual displayed figures are rounded; therefore adding only the visible rounded rows may not exactly match the report total.

![October 2026 daily cost details and report total](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-12-oct-table-verified.png)

*October 2026 daily cost details and report total.*

---

**Part B — Compartment-level Cost Analysis**

**Step 13 — Select Compartment as the grouping dimension**

Open **Grouping dimensions** and choose **Compartment**. This makes it possible to compare spending linked to resources in different compartments.

![Compartment selected in Grouping dimensions](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-13-select-compartment-verified.png)

*Compartment selected in Grouping dimensions.*

**Step 14 — Select the compartment display options**

After selecting **Compartment**, use the additional choices visible on the page:

- **Display as → Compartment Name** shows the compartment name instead of its OCID or path.
- **Compartment Level → All** includes the available compartment levels in the selected analysis scope.

Select **Apply** to update the report.

![Compartment grouping settings, Display as and Compartment Level](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-14-compartment-options-verified.png)

*Compartment grouping settings, Display as and Compartment Level.*

**Step 15 — View the compartment-level chart**

The resulting chart displays **ComputeandStorage** and **networkcompartment** in the legend. In this example, the visible **SGD 0.07** charge on **November 3, 2026** is associated with **ComputeandStorage**; **networkcompartment** has no visible positive bar. This helps identify which compartment is contributing to the cost.

![November cost grouped by compartment](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-15-compartment-chart-verified.png)

*November cost grouped by compartment.*

---

**Part C — Tag-level Cost Analysis**

**Step 16 — Select Tag under Grouping dimensions**

Open **Grouping dimensions** and locate **Tag** in the dropdown, as highlighted in the screenshot. The screenshot shows the menu open before Tag is selected. Choose **Tag**, then click **Apply**. Cost Analysis groups the result using available tag combinations. Tags are useful for identifying expenses associated with an application or project across multiple compartments.

![Tag option in Grouping dimensions](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-18-select-tag-verified.png)

*Tag option outlined in the grouping menu (before selection).*

**Step 17 — View the tag-level cost chart**

The screenshot shows the tag **amazontag / environment / test** and a separate **Others** category. In this example, the **SGD 0.07** November 3 charge is displayed under **Others**, not under the named tag. A visible tag in the legend does not mean that it incurred the charge.

![Tag-level cost chart showing tagged and Other costs](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-16-tag-chart-verified.png)

*Tag-level cost chart showing tagged and Other costs.*

**Step 18 — Check the tag-level details table**

The details table confirms the exact breakdown shown in the screenshot:

| Cost category | Displayed total (SGD) |
|---|---:|
| amazontag / environment / test | 0.00 |
| Others | 0.07 |
| **Total** | **0.07** |

This is why selecting the correct tag, or adding a **Tag** filter where available, is important when calculating application costs.

![Tag-level details with SGD 0.07 shown under Others](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-17-tag-table-verified.png)

*Tag-level details with SGD 0.07 shown under Others.*

**Step 19 — Illustrative example: Myntra application across compartments**

Suppose **Myntra** runs resources in four compartments: **ComputeandStorage**, **Network**, **Database**, and **Application**. Apply a common tag such as **Application = Myntra** to the relevant supported resources. Cost Analysis can then group or filter costs using that tag to understand the combined application cost, rather than opening each compartment separately.

**Note:** The Myntra illustration explains the concept; the actual OCI tag screenshot above uses `amazontag / environment / test`. These are separate examples.

![Illustrative example of service, compartment and tag cost reporting](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-19-illustrative-example-verified.png)

*Illustrative example of service, compartment and tag cost reporting.*

---

**Summary**

| Analysis level | Main question | Example |
|---|---|---|
| **Service** | Which OCI service generated the cost? | Compute incurred SGD 0.07 in the November example. |
| **Compartment** | Which compartment contains the spending resources? | ComputeandStorage shows the November charge. |
| **Tag** | Which tagged application or project incurred the cost? | The displayed `amazontag` value shows SGD 0.00 and Others shows SGD 0.07. |

**Conclusion**

OCI Cost Analysis provides several ways to classify cloud spending. Service grouping identifies the charged services, compartment grouping shows where the costs arise in the resource organisation, and tag grouping supports cross-compartment application cost analysis. **Cost Analysis figures are estimates and may differ from invoiced amounts. Usage data can be delayed.**

