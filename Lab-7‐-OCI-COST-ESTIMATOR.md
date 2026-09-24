# OCI Cloud Cost Estimator (Oracle India) - Step-by-Step Lab

This lab starts from Oracle India's official **OCI Cloud Cost Estimator** page:

[https://www.oracle.com/in/cloud/costestimator.html](https://www.oracle.com/in/cloud/costestimator.html)

The estimator helps calculate an expected monthly cost for selected Oracle Cloud Infrastructure services before they are deployed.

> **Important:** The estimator is a planning and evaluation tool. It does not provide an official Oracle quotation. Prices can change according to the current price list, selected currency, service configuration, pricing model, and usage.

## Lab Setting: United States or India

Use the following order when selecting the display country and currency:

| Priority | Country | Currency | When to use |
|---|---|---|---|
| 1 | United States | `USD - US Dollar` | Default option for this lab |
| 2 | India | `INR - Indian Rupee` | Use only when India and INR are available in the live estimator |

The estimator's **country and currency** settings control how prices are displayed. They do not deploy resources into an OCI region. The OCI deployment region, such as **US East (Ashburn)** or **India West (Mumbai)**, is selected separately when the resource is created in OCI Console.

![Step 1 - Use United States USD or India INR](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-01-country-currency-us-india.png)

---

## Step 1: Open the OCI Cost Estimator

Open the following official Oracle India page:

[https://www.oracle.com/in/cloud/costestimator.html](https://www.oracle.com/in/cloud/costestimator.html)

1. Open the country selector.
2. Select **United States** by default.
3. Confirm **USD - US Dollar**.
4. If **India** is available and an Indian-currency estimate is required, select **India** and confirm **INR - Indian Rupee**.
5. Do not use another country or currency for this lab.

If the interactive estimator displays **Site Unavailable**, refresh it later in a normal browser session and confirm that JavaScript and cookies are enabled. Continue the lab only after the estimator interface has loaded.

---

## Step 2: Add a Virtual Machine

1. Keep the **Services** tab selected.
2. Select **All Categories**, or filter for Core Infrastructure if that option is available.
3. Locate **Virtual Machine**.
4. Select **Load**.

The Virtual Machine configuration is added to **My Estimate**.

![Step 2 - Load Virtual Machine](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-02-load-virtual-machine.png)

---

## Step 3: Configure the Compute VM

Review and configure these fields:

| Setting | Example value |
|---|---|
| Processor | AMD |
| Shape | `VM.Standard.E4.Flex` or the closest currently available flexible shape |
| OCPU | `1` |
| Memory | `8 GB` |
| OS image | Oracle Linux or another required image |
| Capacity type | On-demand |
| Burstable | No |
| Boot volume | `50 GB`, Balanced |

The estimator recalculates the total in the selected currency. Use the current **USD** value, or **INR** when India is available and selected.

![Step 3 - Configure VM using live USD or INR values](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-03-configure-vm.png)

---

## Step 4: Configure Utilization

1. Locate **Utilization**.
2. Select **Edit**.
3. Enter the number of instances.
4. Select either:
   - **Hours per Day and Days per Month**, or
   - **Hours per Month**.
5. Select **Save**.

For a continuously running resource:

```text
1 instance x 24 hours/day x 31 days/month = 744 instance-hours/month
```

For a business-hours resource:

```text
1 instance x 10 hours/day x 22 days/month = 220 instance-hours/month
```

![Step 4 - Edit utilization](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-04-edit-utilization.png)

---

## Practical Example 1: One Compute VM

Create the following estimate:

| Parameter | Value |
|---|---|
| Country | United States, or India when available |
| Currency | USD, or INR when India is selected |
| Instances | `1` |
| Processor | AMD |
| Flexible shape | `VM.Standard.E4.Flex` or current equivalent |
| OCPU | `1` |
| Memory | `8 GB` |
| Utilization | `744 hours/month` |
| Boot volume | `50 GB`, Balanced |

Procedure:

1. Load **Virtual Machine**.
2. Set the processor, shape, OCPU, and memory.
3. Configure the 50 GB Balanced boot volume.
4. Enter 744 hours/month.
5. Record the Compute subtotal, boot-volume subtotal, and complete monthly estimate in USD or INR.

![Practical example - Configure one Compute VM](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-03-configure-vm.png)

---

## Practical Example 2: Compare Two Operating Schedules

Compare the same VM under two utilization assumptions:

| Scenario | Calculation |
|---|---|
| Continuous workload | `1 x 24 x 31 = 744 hours/month` |
| Business-hours workload | `1 x 10 x 22 = 220 hours/month` |

1. Calculate the VM at 744 hours/month.
2. Record the monthly total.
3. Select **Edit** under Utilization.
4. Change utilization to 220 hours/month.
5. Save and record the recalculated total.
6. Compare the two totals in the same currency.

Changing utilization in the estimator does not create an automatic OCI shutdown schedule. It only changes the estimate assumption.

![Practical example - Compare operating hours](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-04-edit-utilization.png)

---

## Step 5: Add Another OCI Service

1. Select **Add configuration**.
2. Open **Services** or **Advanced Search**.
3. Find another required service, such as:
   - Object Storage
   - Block Volumes
   - Load Balancer
   - Autonomous AI Database
4. Select **Load** or **Add**.
5. Configure the required capacity and utilization.

![Step 5 - Add another OCI service](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-05-add-configuration.png)

---

## Practical Example 3: Small Multi-Service Estimate

Create an estimate containing:

| Service | Example configuration |
|---|---|
| Compute VM | 1 OCPU, 8 GB memory, 744 hours/month |
| Boot volume | 50 GB Balanced |
| Object Storage | 500 GB Standard Storage |

1. Complete Practical Example 1.
2. Select **Add configuration**.
3. Search for **Object Storage**.
4. Load the required Object Storage service.
5. Enter `500 GB` for expected storage capacity.
6. Review each service subtotal.
7. Review the combined monthly total in USD or INR.

The following USD example demonstrates the relationship between individual service costs and the complete configuration total. Its interface is an earlier estimator layout, so use it only to understand the cost breakdown—not for current button locations.

![Practical USD example - Service cost breakdown](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-11-usd-cost-breakdown.png)

---

## Practical Example 4: Autonomous Database in USD

This example demonstrates another Generation 2 service configuration using USD:

| Parameter | Example value shown |
|---|---|
| Service | Autonomous Database |
| Deployment type | Serverless |
| Workload | Transaction Processing and Mixed |
| Metric | ECPU |
| License | License Included |
| Utilization | 744 hours/month |

1. Select **Add configuration**.
2. Search for **Autonomous Database**.
3. Load the service.
4. Select the deployment, workload, metric, and license type.
5. Enter the required ECPU and storage values.
6. Review the monthly USD estimate.

![Practical USD example - Autonomous Database](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-12-usd-autonomous-database.png)

> Prices shown in screenshots are examples from their capture dates. Always use the current live estimator value.

---

## Step 6: Load a Reference Architecture

1. Select **Add configuration**.
2. Open **Reference architectures**.
3. Choose an architecture and size.
4. Select **Load**.
5. Review every automatically added service.
6. Remove unnecessary services and correct all capacities and utilization values.

![Step 6 - Load a reference architecture](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-06-reference-architectures.png)

---

## Step 7: Rename the Estimate

1. Select the **pencil icon** beside **My Estimate**.
2. Enter a meaningful name, such as:

```text
SHA OCI - US Compute and Storage Estimate
```

or:

```text
SHA OCI - India Compute and Storage Estimate
```

3. Save the name.

![Step 7 - Rename the estimate](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-07-rename-estimate.png)

---

## Step 8: Export the Estimate

1. Select the **three-dot menu** beside the estimate name.
2. Select **Export**.

![Step 8 - Open Export](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-08-open-export-menu.png)

3. Select the required format:
   - **XLS** for a formatted spreadsheet.
   - **CSV** for tabular analysis.
   - **JSON** when the estimate must be imported back into Generation 2.
4. Confirm the file name.
5. Select **Export**.

![Step 8 - Export JSON](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-09-export-json.png)

---

## Step 9: Import a Saved Estimate

1. Open the three-dot estimate menu.
2. Select **Import**.
3. Select or drag the exported JSON file into the window.
4. Confirm the selected file.
5. Select **Import**.
6. Review all imported values and the latest USD or INR pricing.

![Step 9 - Import JSON](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/oci-cost-estimator-10-import-json.png)

---

## Country, Currency, and Region Checklist

Before saving the estimate, confirm:

- Country is **United States** or **India**, according to availability.
- Currency is **USD** for United States or **INR** for India.
- Every comparison uses the same currency.
- The intended deployment region supports the selected services and shapes.
- Region selection will occur separately in OCI Console during deployment.
- Instance count and operating hours are realistic.
- OCPU, memory, operating system, boot volume, and capacity type are correct.
- Additional services such as Object Storage, database, backup, load balancing, and outbound data transfer are included when required.
- The monthly total is treated as an estimate rather than an official quotation.
- JSON is retained when the estimate needs to be imported later.

## References

- [Oracle Cloud Cost Estimator - India](https://www.oracle.com/in/cloud/costestimator.html)
- [Oracle Documentation - Estimating Monthly Costs](https://docs.oracle.com/en-us/iaas/Content/Billing/Tasks/signingup_topic-Estimating_Costs.htm)
- [Oracle Cloud Pricing](https://www.oracle.com/cloud/pricing/)
- [USD Compute cost-breakdown screenshot reference](https://thekoguryo.github.io/oci/chapter-appendix/1/)
- [USD Autonomous Database screenshot reference](https://forums.oracle.com/ords/apexds/post/minimum-cost-for-serverless-ecpu-autonomous-database-4918)

> Screenshots have been cropped or annotated for training clarity. Controls and prices may change after publication.
