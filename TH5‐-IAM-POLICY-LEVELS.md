# OCI IAM Policy Levels: `inspect`, `read`, `use`, and `manage`

## Overview

Oracle Cloud Infrastructure (OCI) Identity and Access Management policies use **verbs** to define how much access a principal receives. The four standard access levels are cumulative:

> **inspect → read → use → manage**

Each level includes the capabilities of the level before it. The exact permissions and API operations still depend on the selected **resource type**.

![OCI IAM Policy Levels](OCI_IAM_Policy_Levels_Infographic.png)

## Policy statement format

```text
Allow <subject> to <verb> <resource-type> in <location> where <conditions>
```

The `where` clause is optional. A basic example is:

```text
Allow group Developers to use instance-family in compartment Development
```

| Element | Purpose | Example |
|---|---|---|
| Subject | Who receives access | `group Developers` |
| Verb | Level of access | `use` |
| Resource type | OCI resources covered | `instance-family` |
| Location | Tenancy or compartment scope | `compartment Development` |
| Condition | Optional restriction | `where request.region = 'uk-london-1'` |

## The four access levels

### 1. `inspect` — discover resources

Provides the lowest access level. It generally allows users to list resources and view limited information without accessing resource contents or user-defined metadata.

```text
Allow group Auditors to inspect instance-family in compartment Production
```

**Typical use:** asset discovery, inventory checks, and basic audit visibility.

### 2. `read` — view resource details

Includes `inspect` and generally adds permission to retrieve resource details, metadata, and—where applicable—the resource itself.

```text
Allow group Operations-Readers to read instance-family in compartment Production
```

**Typical use:** monitoring, troubleshooting, reporting, and read-only operational access.

### 3. `use` — operate existing resources

Includes `read` and allows users to work with existing resources. The permitted actions vary by service, but `use` generally does not include creating or deleting the primary resource.

```text
Allow group Compute-Operators to use instance-family in compartment Production
```

**Typical use:** day-to-day operations, such as starting or stopping existing resources when supported by the service.

### 4. `manage` — full resource administration

Includes `use` and grants all permissions defined for the resource type. This is the broadest verb and can include creating, updating, moving, and deleting resources.

```text
Allow group Compute-Admins to manage instance-family in compartment Production
```

**Typical use:** administrators responsible for the complete resource lifecycle.

## Quick comparison

| Level | Includes | General capability | Example persona |
|---|---|---|---|
| `inspect` | — | List resources; view limited information | Auditor |
| `read` | `inspect` | View resource details and metadata | Read-only analyst |
| `use` | `read` | Operate existing resources | Cloud operator |
| `manage` | `use` | Full lifecycle administration | Cloud administrator |

> **Important:** A verb does not represent the same API operations for every service. OCI evaluates the combination of the verb and resource type. Always confirm the service-specific permissions before granting production access.

## Access level versus policy scope

The **verb** controls what a principal can do, while the **location** controls where the access applies.

| Scope | Example | Effect |
|---|---|---|
| Tenancy | `in tenancy` | Applies across the tenancy, subject to the selected resource type and conditions |
| Compartment | `in compartment Production` | Applies to the named compartment and, by default, its child compartments |
| Compartment path | `in compartment Parent:Child` | Targets a nested compartment |

For example, these statements use the same access level but different scopes:

```text
Allow group Network-Admins to manage virtual-network-family in tenancy
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

## Least-privilege design

- Start with the lowest verb that supports the job requirement.
- Prefer a specific resource type over `all-resources`.
- Limit access to the required compartment whenever tenancy-wide access is unnecessary.
- Add conditions for attributes such as region, tags, or request context when appropriate.
- Separate read-only, operator, and administrator groups.
- Review service documentation because an operation may require permissions for more than one resource type.
- Periodically remove unused statements and group memberships.

## Common mistakes

- Assuming `use` includes resource creation or deletion.
- Granting `manage all-resources in tenancy` for routine administration.
- Treating the verb as a universal list of API operations across every OCI service.
- Forgetting that family resource types can include several individual resource types.
- Ignoring supporting permissions required by related services, such as networking or storage.
- Assuming `inspect` always hides all details; some services have documented exceptions.

## Interview-ready summary

> OCI IAM policies use four cumulative verbs: `inspect`, `read`, `use`, and `manage`. I select the lowest verb that meets the operational need, combine it with a precise resource type, and restrict the statement to the required compartment or tenancy scope. Because each service maps verbs to specific permissions and API operations, I validate the service-specific policy reference before applying access in production.

## Reference

- [Oracle Cloud Infrastructure documentation — How Policies Work](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policies.htm)


<img width="1600" height="1100" alt="OCI_IAM_Policy_Levels_Infographic" src="https://github.com/user-attachments/assets/46a6b4d6-9e2d-484b-ac3e-700a2fde80cd" />
