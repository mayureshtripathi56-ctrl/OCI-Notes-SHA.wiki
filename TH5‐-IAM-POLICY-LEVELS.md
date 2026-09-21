# OCI IAM Policy Levels

## Overview

Oracle Cloud Infrastructure (OCI) Identity and Access Management policies control **who can access which resources, at what level, and in which location**.

OCI uses four standard policy verbs, arranged from the lowest to the highest level of access:

```text
inspect  ->  read  ->  use  ->  manage
```

Each higher level generally includes the capabilities of the levels before it. However, the exact permissions depend on the combination of the **verb** and **resource type**.

<!-- Insert the OCI IAM Policy Levels infographic here after uploading it to GitHub. -->

## Standard policy syntax

```text
Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name>
```

For tenancy-wide access, use:

```text
Allow group <group-name> to <verb> <resource-type> in tenancy
```

### Example

```text
Allow group Compute-Operators to use instance-family in compartment Production
```

This statement contains four main components:

| Component | Meaning | Example |
|---|---|---|
| Subject | The group receiving access | `group Compute-Operators` |
| Verb | The level of access | `use` |
| Resource type | The resources covered | `instance-family` |
| Location | Where the access applies | `compartment Production` |

## 1. `inspect` - Discover resources

`inspect` is the lowest access level. It generally allows a group to list resources and view limited information.

```text
Allow group Auditors to inspect instance-family in compartment Production
```

**Typical use cases:**

- Resource inventory
- Basic auditing
- Viewing resource names and identifiers
- Discovering whether resources exist

> Some OCI services provide more information through `inspect` than others. For example, listing policies includes their contents, and networking list operations can return configuration details.

## 2. `read` - View resource details

`read` includes `inspect` and generally adds permission to retrieve resource details, user-defined metadata, and the resource itself where applicable.

```text
Allow group Operations-Readers to read instance-family in compartment Production
```

**Typical use cases:**

- Monitoring resources
- Troubleshooting
- Reviewing configurations
- Read-only reporting

## 3. `use` - Operate existing resources

`use` includes `read` and allows a group to work with existing resources. The permitted actions vary by service.

```text
Allow group Compute-Operators to use instance-family in compartment Production
```

**Typical use cases:**

- Starting or stopping existing resources when supported
- Performing routine operational tasks
- Updating resources when the update is not equivalent to creating a new resource

> In general, `use` does not include permission to create or delete the primary resource.

## 4. `manage` - Full resource administration

`manage` includes all permissions defined for the selected resource type. It is the broadest OCI policy verb.

```text
Allow group Compute-Admins to manage instance-family in compartment Production
```

**Typical use cases:**

- Creating resources
- Updating resources
- Moving resources
- Deleting resources
- Managing the complete resource lifecycle

## Quick comparison

| Policy level | Includes | General capability | Typical user |
|---|---|---|---|
| `inspect` | - | List resources and view limited information | Third-party auditor |
| `read` | `inspect` | View metadata and resource details | Internal auditor or analyst |
| `use` | `read` | Operate existing resources | Cloud operator |
| `manage` | `use` | Perform all operations defined for the resource type | Cloud administrator |

## Access level and policy scope

The policy verb defines **what** a group can do. The location defines **where** it can do it.

### Compartment-level policy

```text
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

The statement applies to the named compartment. Through policy inheritance, it also applies to its child compartments.

### Tenancy-level policy

```text
Allow group Network-Admins to manage virtual-network-family in tenancy
```

This statement applies across the tenancy and should therefore be granted carefully.

## Practical policy examples

### Allow auditors to list compute resources

```text
Allow group Auditors to inspect instance-family in compartment Production
```

### Provide read-only access to Object Storage buckets

```text
Allow group Storage-Readers to read buckets in compartment Production
```

### Allow operators to work with existing compute resources

```text
Allow group Compute-Operators to use instance-family in compartment Production
```

### Allow administrators to manage compute resources

```text
Allow group Compute-Admins to manage instance-family in compartment Production
```

### Allow compute administrators to use an existing network

```text
Allow group Compute-Admins to use virtual-network-family in compartment Network
```

This supporting statement may be required when compute instances use network resources located in another compartment.

## Least-privilege best practices

- Begin with the lowest verb that supports the required task.
- Use specific resource types instead of `all-resources` whenever possible.
- Restrict access to the required compartment instead of the whole tenancy.
- Separate auditor, reader, operator, and administrator responsibilities.
- Review the service-specific policy reference before granting production access.
- Remember that some operations require access to multiple resource types.
- Review group membership and policy statements regularly.

## Common mistakes

- Assuming `use` allows users to create or delete resources.
- Granting `manage all-resources in tenancy` for routine operational work.
- Assuming a verb maps to identical API operations across all OCI services.
- Forgetting supporting permissions for networking, volumes, or other dependent resources.
- Using a family resource type without understanding the individual resource types included in it.
- Confusing the policy's access level with the compartment where the policy is attached.

## Key takeaway

> OCI IAM access increases from `inspect` to `read`, `use`, and finally `manage`. A secure policy combines the lowest suitable verb with a precise resource type and the smallest necessary scope.

## Interview-ready explanation

> OCI IAM policies use four cumulative access levels: `inspect`, `read`, `use`, and `manage`. I apply least privilege by selecting the lowest verb that meets the business requirement, restricting it to the appropriate resource type and compartment, and validating the service-specific permissions before using the policy in production.

## Official reference

- [Oracle Cloud Infrastructure - How Policies Work](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policies.htm)

<img width="1600" height="1100" alt="OCI_IAM_Policy_Levels_Infographic" src="https://github.com/user-attachments/assets/1a3341e2-9512-463b-b934-c78b73116f62" />
