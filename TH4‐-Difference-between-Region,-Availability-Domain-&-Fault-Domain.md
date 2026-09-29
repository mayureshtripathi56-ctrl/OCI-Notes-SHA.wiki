# OCI Region, Availability Domain and Fault Domain

## Overview

Oracle Cloud Infrastructure (OCI) organizes its physical infrastructure in three levels:

```text
Region
  └── One or more Availability Domains
        └── Three Fault Domains per Availability Domain
```

These levels help architects place resources according to **location, availability, fault isolation, latency, and disaster-recovery requirements**.

![OCI Region, Availability Domain and Fault Domain](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/OCI_Region_AD_FD_Infographic.png)

---

## 1. Region

A **Region** is a localized geographic area that contains one or more Availability Domains.

Examples:

- **India West (Mumbai):** `ap-mumbai-1`
- **India South (Hyderabad):** `ap-hyderabad-1`
- **US East (Ashburn):** `us-ashburn-1`

### Key Characteristics

- Regions are geographically separated and operate independently.
- A region contains **one or more Availability Domains**; the number varies by region.
- Organizations normally select a region according to user latency, service availability, regulatory requirements, data residency, and disaster-recovery strategy.
- Deploying in another region can protect against a region-wide event.

> **Simple meaning:** A Region is the geographic location where OCI services are deployed.

---

## 2. Availability Domain

An **Availability Domain (AD)** is one or more data centers located within an OCI region.

Availability Domains in the same region are isolated from one another. They do not share critical infrastructure such as power, cooling, or the internal AD network. They are connected through a low-latency, high-bandwidth network, and traffic between ADs is encrypted.

### Key Characteristics

- An OCI region may have one AD or multiple ADs.
- AD isolation reduces the chance that a failure in one AD affects another.
- Multi-AD regions allow applications to distribute components across isolated locations for higher availability.
- Compute instances and block volumes are examples of AD-specific resources.

> **Simple meaning:** An Availability Domain is an isolated data-center location inside a Region.

---

## 3. Fault Domain

A **Fault Domain (FD)** is a logical grouping of hardware and infrastructure within an Availability Domain.

Each OCI Availability Domain contains **three Fault Domains**. They provide anti-affinity by allowing instances to be placed on separate physical infrastructure.

### Key Characteristics

- Fault Domains are named `FAULT-DOMAIN-1`, `FAULT-DOMAIN-2`, and `FAULT-DOMAIN-3`.
- They protect workloads from localized hardware failures.
- They reduce the effect of planned Compute hardware maintenance.
- Fault-domain placement can be selected for supported resources when they are launched.
- If no FD is specified, OCI selects one and makes a best-effort anti-affinity placement while considering available capacity.

> **Simple meaning:** A Fault Domain is a hardware-isolation group inside an Availability Domain.

---

## Professional Comparison

| Area | Region | Availability Domain | Fault Domain |
|---|---|---|---|
| **Scope** | Geographic area | One or more isolated data centers inside a region | Hardware grouping inside an AD |
| **Quantity** | OCI provides multiple global regions | One or more per region | Three per AD |
| **Primary purpose** | Location, data residency, service reach and regional DR | Data-center-level isolation and high availability | Hardware anti-affinity and maintenance isolation |
| **Failure boundary** | Region-wide event | Power, cooling, network or data-center-scale event | Localized hardware failure or Compute maintenance |
| **Connectivity** | Connected across geographic distances | Low-latency, high-bandwidth connectivity within a region | Internal placement boundary within an AD |
| **Architecture use** | Select the deployment geography; use another region for regional DR | Distribute application components across ADs where available | Distribute instances across FDs within an AD |
| **Example** | `ap-mumbai-1` | Tenancy-specific AD name | `FAULT-DOMAIN-1` |

---

## OCI Infrastructure Hierarchy

```text
OCI Realm
  │
  └── Region
       │
       ├── Availability Domain 1
       │     ├── Fault Domain 1
       │     ├── Fault Domain 2
       │     └── Fault Domain 3
       │
       └── Availability Domain 2 (if available in that region)
             ├── Fault Domain 1
             ├── Fault Domain 2
             └── Fault Domain 3
```

> Availability Domain names are tenancy-specific. 

---

## Easy Memory Model

```text
Region              = Geographic area
Availability Domain = Isolated data-center location
Fault Domain        = Hardware-isolation group
```

Or remember:

> **Region contains max 3 ADs as per oci policy, and every AD contains three FDs.**

---

## Definition

**An OCI Region is a localized geographic area containing one or more Availability Domains. An Availability Domain is an isolated data-center location within a region, while a Fault Domain is one of three hardware groupings inside an AD. Architects use regions for geographic placement and regional disaster recovery, ADs for data-center-level availability, and FDs for hardware anti-affinity and maintenance protection.**

## Key Takeaway

> **Region decides where the workload runs, Availability Domain separates data-center failure boundaries, and Fault Domain separates hardware failure boundaries within an AD.**




