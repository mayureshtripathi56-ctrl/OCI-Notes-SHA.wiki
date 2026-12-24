# OCI Budgets

A **budget** in Oracle Cloud Infrastructure (OCI) is the amount you plan to spend over a month or a custom period. OCI compares spending against that amount and can email you when actual or forecast spending crosses a threshold you choose.

For example, a team plans to spend **SGD 50 per month** in the `ComputeandStorage` compartment. An alert at **80%** gives the team a chance to review costs when spending reaches **SGD 40**, with SGD 10 left in the plan at that point.

> A budget is a **soft limit**. Resources continue to run and can incur charges beyond the budget amount. OCI evaluates budget alerts every 24 hours, so spending may be higher by the time the email arrives.

## Create a monthly budget

**Step 1 — Open the navigation menu**

Sign in to the OCI Console and select the menu icon (☰) in the upper-left corner of the Home page.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4007a4b6-ee33-44ca-8e03-565ec941d65a" alt="Navigation menu on the OCI Console Home page" width="900" />
</p>

**Step 2 — Go to Budgets**

Select **Billing & Cost Management**. Under **Cost Management**, select **Budgets**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ad2d3d46-1a45-4ca9-a42e-a059790ce186" alt="Budgets link under Cost Management" width="900" />
</p>

**Step 3 — Start a new budget**

On the **Budgets** page, select **Create Budget**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3c4e8237-f00e-402d-91e8-da608488404b" alt="Create Budget button above the budget list" width="900" />
</p>

**Step 4 — Choose which costs to track**

Enter a name and description. Under **Budget Scope**, select **Compartment** to track spending by location in the compartment hierarchy. The **Tags** option lets you group costs by a shared tag across compartments.

| Field | Value for this example |
| --- | --- |
| Name | `computeandstorage` |
| Description | Instance and block volume spending |
| Budget Scope | Compartment |
| Target Compartment | `hub_compartment` → `ComputeandStorage` |
| Schedule | Monthly |
| Budget Amount (in SGD) | 50 |

**Check the target before continuing.** The form below still shows the root compartment. Open **Target Compartment**, expand `hub_compartment` and select `ComputeandStorage`. Leaving the root selected would track spending across the tenancy.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a75197e9-02bb-4092-a433-124334099c31" alt="Create Budget form with the root target still selected and a monthly amount of SGD 50" width="900" />
</p>

The target determines which charges count. OCI includes all spending in the selected compartment and its child compartments. If the compartment also contains a database, its charges count even when the description mentions only instances and block volumes.

**Step 5 — Set the budget period and alert conditions**

Set **Day of the month to begin budget processing** to **1**. Each budget period then runs from the first through the last day of the month in UTC. For a one-time project with fixed dates, choose **Custom (non-recurring)** in the schedule instead.

Under **Budget Alert Rule (optional)**, choose the following settings.

| Setting | Select | What it means |
| --- | --- | --- |
| Threshold Metric | **Actual Spend** | OCI checks charges already incurred during the period. **Forecast Spend** uses the estimated total by the end of the period. |
| Threshold Type | **Percentage of Budget** | The threshold changes with the budget amount. **Absolute Amount** keeps the threshold at a fixed currency value. |

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e47a2b1-3dae-44ca-a4c4-809cfb45d70f" alt="Monthly processing begins on day 1 with Actual Spend and Percentage of Budget selected" width="900" />
</p>

**Step 6 — Set the threshold and email recipients**

Enter **80** in **Threshold %**. Under **Email Recipients**, enter the addresses of the people responsible for reviewing costs. In **Email Message**, include the compartment name and the action to take.

> The ComputeandStorage compartment has reached 80% of its monthly budget. Please review current spending in Cost Analysis.

Confirm the target compartment, amount and alert settings, then select **Create**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a38e5b20-e6de-4f16-8786-3a9eb6aa0acf" alt="Threshold of 80 percent, email recipient and message fields, and the Create button" width="900" />
</p>

## Verify the budget and alert rule

**Step 7 — Confirm the budget is active**

Find `computeandstorage` in the **Budgets** list. Check that **Status** is **Active**, **Budget Type** is **Monthly**, **Target** is `ComputeandStorage` and **Amount** is **SGD 50**. Select the budget name to open it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0740469a-453c-446a-9547-2316fc1790c7" alt="Active monthly budget of SGD 50 targeting ComputeandStorage" width="900" />
</p>

**Step 8 — Review spending and the target path**

On the **Budget Details** tab, confirm that **Target** ends in `hub_compartment/ComputeandStorage`. Compare **Spent** (charges recorded so far) with **Forecast** (estimated total for the period). An **N/A** entry means the value is unavailable. It does not establish that spending is zero.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd88925d-d70d-453a-950d-039d73f908fb" alt="Budget details showing the compartment path, monthly period and unavailable spending figures" width="900" />
</p>

**Step 9 — Verify the alert rule**

Open **Budget Alert Rules**. Confirm that the row shows **80%** under **Threshold** and **Actual Spend** under **Threshold Metric**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0b36a57-ec12-4b78-b299-161363696abf" alt="Saved budget alert rule with an 80 percent threshold for actual spending" width="900" />
</p>

The rule is now configured to check actual spending against **SGD 40**. To add a separate warning based on projected spending, select **Create Budget Alert Rule** and choose **Forecast Spend**.


