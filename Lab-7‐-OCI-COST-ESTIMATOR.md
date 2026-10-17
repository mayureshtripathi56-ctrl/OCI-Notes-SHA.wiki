# Oracle Cloud Cost Estimator — India (INR)

The **Oracle Cloud Cost Estimator** helps us check the expected monthly cost of cloud resources before using them. In this lab, I estimated the cost of **one Virtual Machine (VM)**, its **boot volume**, and **one extra block volume** in **Indian Rupees (INR)**.

**Calculator:** https://www.oracle.com/in/cloud/costestimator.html

**Step 1 — Open the calculator and rename the estimate**

1. Open the Oracle India calculator link above.
2. In the currency dropdown, select **INR – Indian Rupee (₹)**.
3. Click the **pencil icon** beside *My Estimate*.
4. Type **Sample Estimate** and click **OK**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-01.png" alt="Live OCI calculator screenshot showing INR currency and edit estimate name" width="900">
</p>

**Step 2 — Add a Virtual Machine**

1. Open the **Services** tab.
2. Under **Most Popular Services**, find **Virtual Machine**.
3. Click **Load**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-02.png" alt="Live calculator Services tab and Virtual Machine Load button" width="620">
</p>

**Step 3 — Enter the VM configuration**

Set the options as shown in the screenshot:

| Option | Value |
| --- | --- |
| Processor | AMD |
| Shape | `VM.Standard.E4.Flex` |
| OCPU | 1 |
| Memory | 8 GB |
| OS Image | Autonomous Linux |
| Capacity type | On-Demand |
| Allow burstable? | No |

Click **Edit** beside **UTILIZATION** to set the running hours in the next step.

The calculator shows the **VM compute cost as ₹2,630.16 per month**. This is for the CPU and memory; the boot-volume cost is shown separately.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-03.png" alt="Live calculator screenshot of VM.Standard.E4.Flex 1 OCPU 8 GB and utilization" width="900">
</p>

**Step 4 — Set the VM utilization**

**Utilization** means how many virtual machines we plan to run and for how many hours. The calculator uses these values to estimate the monthly VM compute cost.

1. In the Virtual Machine section, click **Edit** beside **UTILIZATION**.
2. Set **Instances = 1** (one virtual machine).
3. Select **Enter Hours per Day and Days per Month**.
4. Enter **Hrs/day = 24** and **Days/month = 31**.
5. Check that the heading displays **1 instance × 744 hrs/month**, then click **Save**.

**Calculation:** `24 hours × 31 days = 744 hours/month`.

This means we are estimating the cost of one VM running for 24 hours every day for 31 days. We can also select **Enter Hours per Month** and type **744** directly. We only need to choose **one** of these two methods.

If we use fewer hours, the estimated VM compute cost goes down; more hours or more VMs generally increase it. For the VM settings in this lab, the compute estimate shown is **₹2,630.16/month**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-04.png" alt="OCI calculator utilization showing one instance, 24 hours per day, 31 days per month and 744 hours per month" width="780">
</p>

**Step 5 — Check the boot volume**

The boot volume is the disk used by the VM to start and run its operating system.

1. Under **Boot Volume – Storage - Block Volumes**, set **Storage capacity = 200 GB**.
2. Select **Performance level = Balanced**. The screen shows **VPU = 10**.
3. Keep **Apply 200GB Free Tier Discount** unchecked, as shown in this lab.

The estimated **boot-volume cost is ₹812.13 per month**. With the VM, the running estimate is **₹3,442.30 per month**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-05.png" alt="Live calculator screenshot of 200 GB balanced boot volume and INR cost" width="900">
</p>

**Step 6 — Add one extra block volume**

1. Click **Add configuration** to add another service to the same estimate.
2. Go to **Services**, choose **Block Volumes**, and click **Load**.
3. This is an **additional data volume**, different from the 200 GB boot volume above.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-06.png" alt="Cropped original screens showing Add configuration and Block Volumes" width="900">
</p>

**Step 7 — Set the additional block volume**

1. Set **Storage capacity = 200 GB**.
2. Select **Performance level = Balanced**, with **VPU = 10**.
3. Keep **Apply 200GB Free Tier Discount** unchecked.

The additional block volume costs **₹812.13 per month**. The estimated total in the screenshot is now **₹4,254.43 per month**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-07.png" alt="Live calculator additional block volume with total INR 4254.43" width="900">
</p>

**Step 8 — Check the final cost**

| Resource | Monthly cost (INR) |
| --- | ---: |
| VM (1 OCPU, 8 GB, 744 hours) | ₹2,630.16 |
| Boot volume (200 GB, Balanced) | ₹812.13 |
| Extra block volume (200 GB, Balanced) | ₹812.13 |
| **Total shown by the calculator** | **₹4,254.43** |

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-cost-india-v2-step-08.png" alt="Final INR cost summary from actual OCI calculator screenshots" width="900">
</p>

**Note:** The calculator is for checking estimated costs; it does **not** create a VM or storage volume. The values can change if the configuration, rates, or free-tier discounts change. The final total may differ by ₹0.01 from adding the displayed rounded component costs.
