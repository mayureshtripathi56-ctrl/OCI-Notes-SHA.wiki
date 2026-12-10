# OCI — Performance Monitoring and Alerting for CPU and Memory Utilization

Performance monitoring in Oracle Cloud Infrastructure (OCI) enables administrators to observe resource utilization, identify potential performance bottlenecks and configure alarms to notify the concerned team when predefined conditions are met.

**CPU utilization** measures the percentage of available processing capacity in use. **Memory utilization** measures the percentage of memory in use. Monitoring these metrics helps determine whether the allocated resources are sufficient for the workload.

An **alarm** evaluates a metric against a defined condition. When the condition persists for the configured trigger delay, the alarm enters the FIRING state and sends a notification to its configured destination. The OCI Notifications service distributes the message through the selected topic to confirmed email and SMS subscriptions, as configured in this lab.

```text
Compute instance (bastion1)
        │ CPU and memory metrics
        ▼
OCI Monitoring → Alarm evaluation
        │ When the trigger condition is satisfied
        ▼
Notifications topic (Instancealerts)
        ├── Email subscription
        └── SMS subscription
```

**Lab configuration**

| Parameter | Configuration |
|---|---|
| Instance | `bastion1` |
| Instance and alarm compartment | `ComputeandStorage` |
| Shape | `VM.Standard.E5.Flex` |
| Region shown in the console | US East (Ashburn) |
| Metric namespace | `oci_computeagent` |
| Notifications topic | `Instancealerts` |
| Topic and subscription compartment | Root compartment |

**Prerequisites:** A running instance emitting compute metrics through the Compute Instance Monitoring plugin of Oracle Cloud Agent, appropriate IAM permissions to manage alarms and access the notification topic, and active, confirmed subscriptions for the required recipients.

> **Important:** For this lab, the topic and its subscriptions must be created in the root compartment before creating the alarms. The instance and alarms remain in `ComputeandStorage`. The root-compartment requirement is a convention of this lab, not a universal OCI restriction.

## A. Modify the instance configuration

If performance analysis identifies insufficient CPU or memory capacity, the resources of a flexible compute instance can be increased. Increasing the resources of an existing instance is called **vertical scaling (scaling up)**. In this demonstration, the configuration is modified before setting up monitoring and alarms. Scaling is not a prerequisite for creating an alarm and should be performed only when justified by workload requirements.

| Resource | Existing configuration | Modified configuration |
|---|---:|---:|
| OCPUs | 1 | 2 |
| Memory | 12 GB | 24 GB |
| Shape | VM.Standard.E5.Flex | VM.Standard.E5.Flex |

**Step 1 — Open the Instances page.**

Open the navigation menu in the OCI Console, select **Compute** and click **Instances**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst01.png" alt="Compute navigation — Instances" width="900" />
</p>

**Step 2 — Select the instance.**

Select the `ComputeandStorage` compartment. Locate `bastion1` and open its details page. The instance is running with 1 OCPU and 12 GB of memory.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst02.png" alt="Initial configuration of bastion1" width="900" />
</p>

**Step 3 — Edit the instance.**

On the instance details page, open **Actions → More actions → Edit**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst03.png" alt="Edit instance from Actions menu" width="900" />
</p>

**Step 4 — Review the shape summary.**

The Edit instance panel displays the existing shape, OCPU count and operating system image. Scroll to the shape series and expand the selected flexible shape.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst04.png" alt="Existing instance shape summary" width="900" />
</p>

**Step 5 — Modify CPU and memory allocation.**

Under **Shape details**, retain `VM.Standard.E5.Flex`. The existing fields show 1 OCPU and 12 GB memory.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst05.png" alt="Original OCPU and memory fields" width="900" />
</p>

Set the number of OCPUs to **2** and the amount of memory to **24 GB**. Keep burstable performance disabled as shown and click **Save changes**.

> Increasing OCPUs or memory can increase compute charges. Confirm available capacity, service limits and workload requirements before resizing.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst06.png" alt="New allocation of 2 OCPUs and 24 GB memory" width="900" />
</p>

**Step 6 — Confirm the reboot.**

OCI prompts for a reboot to apply the updated instance properties. Click **Reboot instance**. Plan for temporary service interruption when making this change on a running server.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst07.png" alt="Confirm instance reboot" width="900" />
</p>

**Step 7 — Verify the updated configuration.**

Return to the Instances page after the reboot. Confirm that `bastion1` is in the Running state and that the updated resource allocation is 2 OCPUs and 24 GB memory.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst08.png" alt="Running instance with updated resources" width="900" />
</p>

## B. Monitor CPU and memory utilization

**Step 1 — Open the Monitoring tab.**

Select `bastion1` from the Instances page and navigate to the **Monitoring** tab.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst09.png" alt="Monitoring tab on instance details" width="900" />
</p>

**Step 2 — Observe the performance metrics.**

The Metrics section displays the CPU Utilization and Memory Utilization charts in the `oci_computeagent` namespace. The horizontal axis represents time (UTC), and the vertical axis represents utilization in percent. The interval and statistic filters control how the chart presents metric data.

The charts show historical utilization and can be used to identify recurring peaks or sustained high usage. The utilization percentages can change after resizing because the available capacity has changed; the charts alone do not establish the cause of a change.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst10.png" alt="CPU and memory utilization charts" width="900" />
</p>

## C. Create an alarm for CPU utilization

**Step 1 — Open the CPU utilization chart options.**

In the Monitoring tab, locate **CPU Utilization** and click the three-dot menu in the upper-right corner of the chart.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst11.png" alt="CPU chart menu" width="900" />
</p>

**Step 2 — Start alarm creation.**

Select **Create an alarm on this query**. Starting from the chart associates the alarm with its metric query and the selected instance; verify the inherited values before saving.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst12.png" alt="Create an alarm on the CPU query" width="900" />
</p>

**Step 3 — Define the alarm name, summary and creation mode.**

The Define alarm page opens. Enter a meaningful name and a brief summary describing the intended alarm condition. Choose **Basic mode** for configuration through console fields. Advanced mode allows the Monitoring Query Language (MQL) expression to be edited directly.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst13.png" alt="Alarm name, summary and creation mode" width="900" />
</p>

Use the following values:

| Field | Value |
|---|---|
| Alarm name | `CPU_Trigger_Alert` |
| Alarm summary | This alarm triggers when average CPU utilization exceeds 70%. |
| Creation mode | Basic mode |

The summary is descriptive text; the actual firing condition is determined by the trigger rule, not the summary.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst14.png" alt="CPU alarm name and summary" width="900" />
</p>

**Step 4 — Configure the metric description.**

Select or verify the following metric fields:

| Field | Configuration | Purpose |
|---|---|---|
| Compartment | `ComputeandStorage` | Locates the monitored resource's metrics. |
| Metric namespace | `oci_computeagent` | Identifies the compute agent metrics. |
| Resource group | Leave blank | No specific custom metric group is required here. |
| Metric name | `CPUUtilization` | Identifies the CPU utilization metric; verify the inherited selection. |
| Interval | 15 minutes | Defines the window of metric data used to calculate each aggregated value. |
| Statistic | Mean | Calculates the average of the data points in the window. |

The initial screen shows the interval as 1 minute. Change it to **15 minutes** as used in the final lab configuration. If the metric name appears blank in the form, verify that CPU Utilization is selected before proceeding; the review page confirms it.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst15.png" alt="Metric description and field explanations" width="900" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst17.png" alt="Set metric interval to 15 minutes" width="900" />
</p>

**Step 5 — Verify metric dimensions.**

Retain the automatically populated `resourceId` dimension corresponding to the OCID of `bastion1`. This restricts the metric query to the selected instance. Keep **Aggregate metric streams** disabled, as shown. Do not remove the resource dimension, because doing so can broaden the alarm to other matching instances.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst16.png" alt="Instance resourceId dimension" width="900" />
</p>

**Step 6 — Configure the trigger rule.**

The trigger rule defines the condition that changes the alarm to FIRING. The initial form displays example/default values. Replace these with the lab-specific settings.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst18.png" alt="Initial trigger rule fields" width="900" />
</p>

| Field | Value |
|---|---|
| Operator | Greater than |
| Value | 70 |
| Trigger delay minutes | 1 |
| Alarm severity | Warning |
| Alarm body | CPU utilization has exceeded the first threshold. Inform the OCI engineer. |

The configured alarm evaluates the **15-minute mean CPU utilization**. When the evaluated value is greater than 70% for the configured one-minute trigger delay, it enters the FIRING state, subject to metric availability and evaluation timing. Exactly 70% does not meet a greater-than condition.

The **interval** determines the aggregation window, the **trigger delay** determines how long the evaluated condition must persist, and **repeat notification** separately determines whether notifications are resent while the alarm remains FIRING. A 15-minute interval does not mean that a notification is sent every 15 minutes.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst19.png" alt="Final CPU trigger rule — greater than 70 percent" width="900" />
</p>

**Step 7 — Review the threshold chart.**

The dashed red line represents the 70% threshold. Compare it with the historical CPU values shown in the chart. The option **Add additional trigger rule** may be used when another condition or severity is required; this lab uses only the displayed warning rule. Click **Next**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst20.png" alt="CPU threshold chart and Next button" width="900" />
</p>

**Step 8 — Define the alarm notification destination.**

In the Define alarm notifications section, retain **Notifications** as the destination service. Select the compartment where the notification topic exists. The initial screen may show `ComputeandStorage`; change it to the **root compartment** for this lab.

Use the already created topic rather than selecting Create a topic.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst21.png" alt="Notification destination fields" width="900" />
</p>

| Field | Value |
|---|---|
| Destination service | Notifications |
| Compartment | Root compartment (`OCILEO65 (root)` in the lab) |
| Topic | `Instancealerts` |
| Notification subject | `Threshold Trigger` |

The notification subject helps recipients identify the alert. The selected topic routes messages to its active subscriptions.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst22.png" alt="CPU alarm linked to Instancealerts in root" width="900" />
</p>

**Step 9 — Configure message grouping and format.**

Retain **Group notifications across metric streams** and **Send formatted messages**. The current alarm applies to one metric stream. Grouping controls how notifications are combined, whereas the message format controls how their contents are presented.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst23.png" alt="Default message grouping and format" width="900" />
</p>

**Step 10 — Configure notification behavior and enable the alarm.**

| Option | Lab setting | Purpose |
|---|---|---|
| Repeat notification | Disabled | No periodic reminders while the alarm remains FIRING. |
| Suppress notifications | Disabled | Notifications are not muted by a suppression rule. |
| Enable alarm | Enabled | Allows monitoring evaluations and qualifying notifications. |
| Tags | None | Optional resource organization. |

Click **Next** to proceed to Review.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst24.png" alt="Alarm enabled and notification behavior" width="900" />
</p>

**Step 11 — Review and create the alarm.**

Verify the alarm name, metric, dimension, 15-minute interval, Mean statistic, threshold, severity and destination. Click **Create**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst25.png" alt="Review and create the CPU alarm" width="900" />
</p>

**Step 12 — Verify the CPU alarm.**

The alarm details page opens. Confirm that `CPU_Trigger_Alert` is **Active**, severity is **Warning**, and the summary describes the configured condition. The current state shown is **OK**, indicating that the alarm is not currently firing.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst26.png" alt="CPU alarm active with current state OK" width="900" />
</p>

Scroll down to verify the 15-minute interval, Mean statistic, resource dimension, formatted messages, grouped notifications and the disabled repeat notification setting. No suppression is configured.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst27.png" alt="CPU alarm metric and notification settings" width="900" />
</p>

## D. Access alarms through the Monitoring service

Alarms can also be accessed centrally without opening an instance's Monitoring tab.

**Step 1 — Open Monitoring.**

From the OCI navigation menu, select **Observability & Management → Monitoring**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst28.png" alt="Observability and Management navigation" width="900" />
</p>

**Step 2 — Open Alarm Definitions.**

From the Monitoring menu, select **Alarm Definitions**. The Alarm Status page can also be used to inspect current alarm states.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst29.png" alt="Alarm Definitions navigation" width="900" />
</p>

**Step 3 — Locate the configured CPU alarm.**

Select the `ComputeandStorage` compartment. The `CPU_Trigger_Alert` alarm appears in the list with Active status, Warning severity and Notifications as the destination.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst30.png" alt="CPU alarm in Alarm Definitions" width="900" />
</p>

**Step 4 — Open the alarm details.**

Click the alarm name to view its configuration and current state.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst31.png" alt="CPU alarm details from central Monitoring page" width="900" />
</p>

## E. Create an alarm for memory utilization

**Step 1 — Navigate to the instance Monitoring tab.**

Go to **Compute → Instances**, open `bastion1` in the `ComputeandStorage` compartment and click **Monitoring**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst32.png" alt="Return to instance Monitoring tab" width="900" />
</p>

**Step 2 — Start alarm creation from the memory chart.**

Locate **Memory Utilization** and open the three-dot menu. Select **Create an alarm on this query**, following the same procedure as for CPU utilization.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst33.png" alt="Memory utilization chart menu" width="900" />
</p>

**Step 3 — Define the memory alarm.**

Enter the alarm name, summary and creation mode as follows:

| Field | Value |
|---|---|
| Alarm name | `Memory_trigger_alert` |
| Alarm summary | This alarm triggers when average memory utilization exceeds 50%. |
| Creation mode | Basic mode |

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst34.png" alt="Memory alarm name and summary" width="900" />
</p>

**Step 4 — Configure the metric description.**

| Field | Value |
|---|---|
| Compartment | `ComputeandStorage` |
| Metric namespace | `oci_computeagent` |
| Resource group | Leave blank |
| Metric name | `MemoryUtilization` |
| Interval | 15 minutes |
| Statistic | Mean |

Retain the inherited `resourceId` for `bastion1` and leave aggregate metric streams disabled, as in the CPU alarm.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst35.png" alt="Memory metric configuration" width="900" />
</p>

**Step 5 — Define the memory trigger rule.**

| Field | Value |
|---|---|
| Operator | Greater than |
| Value | 50 |
| Trigger delay minutes | 1 |
| Alarm severity | Warning |
| Alarm body | High memory usage alert. Inform the OCI engineer. |

The alarm enters the FIRING state when the evaluated 15-minute mean memory utilization is greater than 50% for the configured one-minute trigger delay. Click **Next**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst36.png" alt="Memory trigger rule — greater than 50 percent" width="900" />
</p>

**Step 6 — Configure alarm notifications.**

| Field | Value |
|---|---|
| Destination service | Notifications |
| Compartment | Root compartment |
| Topic | `Instancealerts` |
| Notification subject | `High Memory usage Alert` |

Use the same message grouping and formatted message settings as the CPU alarm. Keep repeat notifications and suppression disabled and ensure the alarm is enabled. Click **Next**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst37.png" alt="Memory alarm notification destination" width="900" />
</p>

**Step 7 — Review and create the memory alarm.**

Review the complete configuration, including the selected instance, threshold, statistic and destination. Click **Create**.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst38.png" alt="Review and create the memory alarm" width="900" />
</p>

**Step 8 — Verify the memory alarm.**

The details page displays `Memory_trigger_alert` as Active, with Warning severity and current state OK. Verify that the summary describes the Mean of MemoryUtilization exceeding 50 with a one-minute trigger delay.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst39.png" alt="Memory alarm active with current state OK" width="900" />
</p>

Scroll down to confirm the 15-minute interval, resourceId, notification topic, message grouping, format and repeat notification behavior.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst40.png" alt="Memory alarm metric and notification details" width="900" />
</p>

## F. Verify both alarms

Navigate to **Observability & Management → Monitoring → Alarm Definitions** and select `ComputeandStorage`. Verify that both alarm definitions are present and enabled.

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Performance_Inst41.png" alt="Final verification of CPU and memory alarm definitions" width="900" />
</p>

| Configuration | CPU alarm | Memory alarm |
|---|---|---|
| Name | `CPU_Trigger_Alert` | `Memory_trigger_alert` |
| Metric | CPUUtilization | MemoryUtilization |
| Threshold condition | Greater than 70% | Greater than 50% |
| Interval | 15 minutes | 15 minutes |
| Statistic | Mean | Mean |
| Trigger delay | 1 minute | 1 minute |
| Severity | Warning | Warning |
| Notification topic | Instancealerts | Instancealerts |
| Notification subject | Threshold Trigger | High Memory usage Alert |
| Repeat notification | Disabled | Disabled |
| Status in the lab | Active | Active |
| State in the details screenshots | OK | OK |

**Result:** The instance configuration was increased from 1 OCPU and 12 GB memory to 2 OCPUs and 24 GB memory. Separate CPU and memory alarms were created for `bastion1`, with the existing root-compartment topic configured as the notification destination. Both alarms were shown as Active and OK on their details pages.

The screenshots establish the configured alarms but do not demonstrate a threshold breach or successful email/SMS delivery. For end-to-end verification, confirm the subscriptions are active, perform an approved controlled test in a non-production environment, inspect the alarm state/history and verify receipt of the notification. Restore any temporary test settings afterward.

> **Note:** Alarm thresholds in this tutorial are selected for the lab. In production, select suitable values based on workload behavior and operational requirements. An alarm notifies the concerned team; it does not automatically resize the instance unless separate automation has been configured.
