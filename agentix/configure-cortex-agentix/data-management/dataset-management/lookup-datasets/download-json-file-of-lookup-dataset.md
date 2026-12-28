---
description: Download lookup dataset data as a JSON file in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Download JSON file of lookup dataset

{% hint style="warning" %}
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
{% endhint %}

You can only download a JSON file for a lookup dataset, where the **Type** set to **Lookup** on the **Dataset Management** page. This option is not available for any other dataset type.

Additionally, you must have at least **Viewer** access to the lookup dataset to perform a download.

When you download a lookup dataset with field names in a foreign language, the downloaded JSON file displays the fields as `COL_<randomstring>` as opposed to returning the fields in the foreign language as expected.

1. Open the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.
2. In the **Datasets** table, right-click the lookup dataset that you want to download as a JSON file, and select **Download**.
