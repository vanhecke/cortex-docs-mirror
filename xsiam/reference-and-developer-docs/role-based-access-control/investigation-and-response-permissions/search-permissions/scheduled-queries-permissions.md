---
description: >-
  Manage access to view, create, and manage automated XQL queries in Cortex
  XSIAM.
tags:
  - cortex-xsiam
---

# Scheduled Queries permissions

Controls access to the Scheduled Queries page (under I**nvestigation & Response** → **Search** → **Scheduled Queries**). This permission governs the automation of XQL queries for continuous threat detection, automated data analytics, and periodic reporting.

| Permission | Description                                                                                                                                                                | Roles Example                                |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| None       | The **Scheduled Queries** page and the **Schedule** button in the **XQL Search** are hidden.                                                                               | Roles restricted from background automation. |
| View       | Read-only access to automated queries. Users can view execution history, active schedules, and the full query text of any scheduled query, but cannot create or edit them. | Compliance auditors.                         |
| View/Edit  | Full management of automated query schedules, including the ability to enable, disable, rename, delete, and modify the execution schedule.                                 | Security engineering and automation roles.   |

### Important Considerations

* **Creating new schedules**: To create a brand-new scheduled query, a user requires View/Edit permissions for both Scheduled Queries and Query Center. This is because scheduling a query submits it for execution, which is a capability controlled by the Query Center.
* **Management of existing schedules**: Managing existing scheduled queries, such as enabling, disabling, or deleting, requires only the **Scheduled Queries** (**View/Edit**) permission.
* **SBAC exemption**: Scheduled queries run on behalf of the user who originally created them and are not restricted by that creator's Scope-Based Access Control (SBAC).
