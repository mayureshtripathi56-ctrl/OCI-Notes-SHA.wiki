# OCI Notifications Service — Topics & Subscriptions

## Overview

The **Notifications service** in Oracle Cloud Infrastructure (OCI) enables communication channels for publishing messages using topics and subscriptions. It follows a **publish–subscribe pattern**, automatically distributing messages, alerts and updates to users, applications or other services whenever a notification is published.

For example, an organization may configure notifications when:

- CPU utilization of a server exceeds 80%.
- Cloud expenditure exceeds a defined budget threshold.
- A particular infrastructure event occurs.
- A monitoring alarm is triggered.

Topics and subscriptions work together to deliver these notifications to the appropriate destinations. The relevant monitoring alarm, budget alert or event rule must be configured separately to publish messages.

## Topics and Subscriptions

**Topic:** A logical communication channel used by OCI Notifications to broadcast messages to multiple subscribers. It acts as a central hub where alerts, events or application messages are published.

In simple terms, a topic represents a common channel for communicating information related to a particular purpose.

| Topic name | Purpose |
| --- | --- |
| `Server_Alerts` | Server-related notifications |
| `Security_Alerts` | Security-related notifications |
| `Budget_Alerts` | Cloud expenditure notifications |
| `Storage_Alerts` | Storage-related notifications |

**Subscription:** A subscription defines the destination and communication method through which a notification is received from a topic. It determines who or what receives the notification and how it is delivered.

A topic can have zero, one or multiple subscriptions. When a message is published to a topic, the Notifications service attempts to deliver it to all active subscriptions, subject to protocol support and delivery conditions.

**Supported subscription types**

| Protocol | Destination or purpose |
| --- | --- |
| Email | Recipient email address |
| SMS | Mobile number (for Monitoring and Service Connector Hub, as shown in the console) |
| PagerDuty | Incident management |
| Slack | Team communication channel |
| HTTPS (Custom URL) | Application or service endpoint |
| Function | Oracle Functions for automated processing |

**How topics and subscriptions work together**

```text
             Publisher (OCI Monitoring)
              CPU utilization > 80%
                       |
                       v
              Topic: Instancealerts
               (Root Compartment)
                       |
              +--------+--------+
              |                 |
              v                 v
        Subscription 1    Subscription 2
             Email              SMS
        (Root Compartment) (Root Compartment)
              |                 |
              v                 v
        Monitoring Team   Monitoring Team
         Email address     Mobile number
```

The diagram illustrates Email and SMS subscriptions for OCI Monitoring alerts. In the practical demonstration below, only an email subscription is created.

| Basis | Topic | Subscription |
| --- | --- | --- |
| Role | Communication channel | Delivery configuration |
| Purpose | Receives published messages | Defines the recipient and delivery method |
| Example | `Instancealerts` | Email subscription for the monitoring team |
| Relationship | Can have multiple subscriptions | Associated with a particular topic |

**Common use cases**

- **Event-driven architecture:** Sending notifications or triggering serverless functions when a configured infrastructure event occurs, such as an instance state change, network change or supported database backup event.
- **Alarms and monitoring:** Sending operational alerts from OCI Monitoring to a DevOps team's Slack channel or email address.

> **Mandatory lab requirement:** Both the topic and subscription must be created in the Root Compartment in this demonstration to centralize their administration and simplify access management for authorized users and services. This is a requirement of this lab configuration, not a universal OCI restriction. Access remains governed by IAM policies.

## How to Create a Topic

**Step 1 — Open the navigation (hamburger) menu.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic1.png" alt="Topic1 — OCI Notifications" width="544" />
</p>

**Step 2 — Select Developer Services.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic2.png" alt="Topic2 — OCI Notifications" width="900" />
</p>

**Step 3 — Under Application Integration, select Notifications.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic3.png" alt="Topic3 — OCI Notifications" width="900" />
</p>

**Step 4 — The Topics page opens. Check the selected compartment.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic4.png" alt="Topic4 — OCI Notifications" width="900" />
</p>

**Step 5 — Select the Root Compartment and click Create topic.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic5.png" alt="Topic5 — OCI Notifications" width="900" />
</p>

**Step 6 — Configure the topic details.**

- **Name:** `Instancealerts`
- **Description:** This notification will be sent to monitoring team
- **Compartment:** Root Compartment (mandatory for this lab)
- **Tags:** Optional

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic6.png" alt="Topic6 — OCI Notifications" width="900" />
</p>

**Step 7 — Review the details and click Create.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic7.png" alt="Topic7 — OCI Notifications" width="900" />
</p>

**Step 8 — Verify that the topic has been created successfully and its state is Active.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_Topic8.png" alt="Topic8 — OCI Notifications" width="900" />
</p>

## How to Create a Subscription

**Step 1 — Open the created topic, Instancealerts.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub1.png" alt="sub1 — OCI Notifications" width="900" />
</p>

**Step 2 — Select the Subscriptions tab.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub2.png" alt="sub2 — OCI Notifications" width="900" />
</p>

**Step 3 — Select the Root Compartment and click Create subscription.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub3.png" alt="sub3 — OCI Notifications" width="900" />
</p>

**Step 4 — Configure the subscription by selecting Email as the protocol and entering the recipient email address.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub4.png" alt="sub4 — OCI Notifications" width="900" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub5.png" alt="sub5 — OCI Notifications" width="900" />
</p>

**Step 5 — Review the configuration and click Create.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub6.png" alt="sub6 — OCI Notifications" width="900" />
</p>

**Step 6 — Verify that the subscription has been created. Its state is Pending until the recipient confirms it.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub7.png" alt="sub7 — OCI Notifications" width="900" />
</p>

**Step 7 — Open the confirmation email received from the OCI no-reply sender and click Confirm subscription.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub8.png" alt="sub8 — OCI Notifications" width="900" />
</p>

**Step 8 — Verify that the subscription confirmation page indicates successful confirmation.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub9.png" alt="sub9 — OCI Notifications" width="900" />
</p>

**Step 9 — Return to the OCI Console and verify that the subscription state is Active. Refresh the page if necessary.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub10.png" alt="sub10 — OCI Notifications" width="900" />
</p>

**Step 10 — Open the subscription to view its details, including the compartment, topic, protocol, endpoint and delivery policy.**

<p align="center">
  <img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/OCI_Notifications_sub11.png" alt="sub11 — OCI Notifications" width="900" />
</p>

> **Note:** In this lab, creation of both the topic and subscription at the Root Compartment level is mandatory. Appropriate IAM permissions are required for authorized access.

**Result:** The `Instancealerts` topic and its email subscription have been successfully created in the Root Compartment. The subscription has been confirmed and is Active. Actual notification delivery can be verified separately by publishing a test message or configuring a monitoring alarm to publish to the topic.








