---
description: Manage access to Cortex XSIAM dataset-level configurations and object sharing.
tags:
  - cortex-xsiam
---

# Dataset Management permissions

Controls whether a user can access the **Dataset Management** page and interact with user-managed datasets (User, Lookup, Dataset Views, and Correlation) through **Settings** → **Configurations** → **Data Management** → **Dataset Management**.

This permission uses a **Disabled**/**Enabled** model. When **Enabled**, additional capabilities appear as checkboxes to further refine what the user can do:

* **Create Datasets**: Enables the **+ Lookup** and **New Dataset View** buttons, allowing the user to create new user-managed datasets. The user who performs this action becomes the **Owner** and is granted the inherent right to edit, delete, and manage sharing for that specific object. By default, newly created datasets are assigned an initial access state (**Restricted** or **Public**) based on your tenant-level access settings.
* **Edit Public Datasets**: Allows the user to modify (append or overwrite) custom datasets set to **Public**, even if they are not the owner.

| Permission | Description                                                                                                                                                | Roles Example                                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Disabled   | Users cannot navigate to the **Dataset Management** page or view datasets they do not own or that have not been shared with them.                          | **SOC Tier-1 Analyst**: Typically only requires querying pre-defined datasets rather than managing the collection itself. |
| Enabled    | Grants access to the **Dataset Management** page. Visibility of specific datasets is then determined by per-object permissions (Owner, Editor, or Viewer). | **SOC Tier-2/3 Analyst**: May need to understand data schemas or manage specific lookup tables during investigations.     |

**Required and recommended permissions**

Consider adding the following permissions to complement dataset management:

| Permission      | Permission Level | Reason                                                                                             |
| --------------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| XQL Search      | Enabled          | Required to run queries against managed datasets and use the `target` command.                     |
| Data Management | View/Edit        | Required if the user also needs to manage ingestion pipelines, parsing rules, or data model rules. |
| Query Library   | Enabled          | Allows users to save and share complex queries that target specific managed datasets.              |
