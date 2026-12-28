---
description: >-
  Learn more about lookup datasets to correlate data from a data source with
  events in your environment.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Lookup datasets

{% hint style="warning" %}
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.
{% endhint %}

Lookup datasets enable you to correlate data from a data source you provide with the events in your environment. For example, you can create a lookup with a list of high-value assets, terminated employees, or service accounts in your environment. Use lookups in your search, detection rules, and threat hunting. Lookups are stored as name-value pairs and are cached for optimal query performance and low latency. By default, newly created lookup datasets are **Restricted**.

Lookup tables support low-frequency changes of up to 1200 modifications per day. Changes are implemented whenever a lookup dataset is edited, where only one person or user can edit the file at a given time. Concurrent users editing the file are not supported.

<details>

<summary>Use case scenarios</summary>

* Investigate threats and respond to cases quickly with the rapid import of IP addresses, file hashes, and other data from CSV files. After you import the data, use lookup name-value pairs for joins and filters in threat hunting and general queries.
* Import business data as a lookup. For example, import user lists with privileged system access, or terminated employees. Then, use the lookup to create allow lists and blocklists to detect or prevent those users from logging in to the network.
* Create allow lists to suppress issues from a group of users, such as users from authorized IP addresses that perform tasks that would normally trigger the issue. Prevent benign events from becoming issues.
* Enrich event data. Use lookups to enrich your event data with name-value combinations derived from external data sources.

</details>

<details>

<summary>How are lookup datasets created?</summary>

You can import or create a lookup dataset, and then reference the values for a certain key, run queries, and take action. Lookup datasets are created by any of the following methods:

* Manual upload from a CSV, TSV, or JSON file to Cortex Cloud from the **Dataset Management** page. For more information, see [Import a lookup dataset](#import-a-lookup-dataset).
* Automatic upload by the Files and Folders Collector.
*   Query results are saved to a lookup dataset. If saved using the **`target`** stage, the **Type** can be either **User** or **Lookup**. For more information, see the [target](https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/cortex-xdr-xql/stages/target) stage.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Important</h3><p>When you create or add data to a lookup dataset using the <code>target</code> stage, the <code>_time</code> field won't be included by default unless you explicitly add it with the <code>fields</code> stage.</p></div>

After a lookup, a dataset is imported, you can always edit the dataset to update the data manually by right-clicking the dataset and selecting **Edit**.

{% hint style="info" %}
### Note

A lookup dataset can only be deleted if there are no other dependencies. For example, if a Correlation Rule is based on a lookup dataset, you wouldn't be able to delete the lookup dataset until you removed the dataset from the XQL query of the Correlation Rule.
{% endhint %}

</details>

<details>

<summary>How to set access permissions for a lookup dataset</summary>

1. Select **Settings** → **Configurations** → **Data Management** → **Dataset Management**.
2. Right-click the lookup dataset and select **Share**.
3. (If sharing is enabled) Search for the **User** or **User Group**.
4. Assign the access level: **Viewer** (query only) or **Editor** (query/modify/edit).
5. Set the **General access** state:
   * **Restricted**: Private to the **Owner** and explicitly added principals.
   * **Public**: Visible to all users with the **Dataset Management** RBAC permission enabled.
6. Click **Save**.

For more information, see [Manage access to datasets](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-datasets).

</details>
