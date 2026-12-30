# Data Pattern Inventory

Path: Cortex Data Security Documentation > Data Security > Data Access Governance > Data Pattern Inventory
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-security/data-access-governance/data-pattern-inventory
When Cortex discovers and scans your data assets, it [classifies](../data-classification/what-is-cortex-data-classification.md) them according to the data patterns those assets contain, such as Email Address, Credit Card Number, or IP Address. Classification shows you what sensitive data you have and where it is stored, but not who can access it. Data access governance (DAG) requires visibility into the relationships between your identities and this sensitive data, which Cortex provides on the **Data Pattern Inventory** page.

To build this view, Cortex calculates your environment's effective permissions and maps them to your sensitive data. For every data pattern detected, the page shows which identities have access, where the data is stored, and its overall exposure. You can use these insights to answer questions like "Who in my organization can access credit card numbers?" and enforce least-privilege access as part of your DAG strategy.

### Data Pattern Inventory page

To open the Data Pattern Inventory, go to **Modules → Data Security → Data Pattern Inventory**.

> **Note:** **Note:** To view this page, you need View permission for Data Security, for example through the Data Security Administrator or Data Security Viewer role. Results are limited to the assets within your scope.

The Data Pattern Inventory lists one row for each data pattern detected in your scanned assets. Each row shows how many identities can access data containing the pattern, so you can see at a glance which types of sensitive data are most widely accessible. The identity count includes every identity that can access at least one asset containing the pattern. Each identity is counted once, however many assets it can access. Group members are counted individually, and public or anonymous access is not included. Identity access data is recalculated daily.

Each row also shows the pattern's data profiles, where and how widely it was found, and how many objects are at risk. An object is at risk if it is stored in an asset with active, unresolved posture issues.

> **Note:** **Note:** To view or manage all data patterns, including those with no detections, go to **Modules → Data Security → Data Classification → Data Patterns**. For more information, see How to create and validate a custom data pattern.

Select a row to open the card for that data pattern. To see where your sensitive data is stored geographically, select **View map** next to the active regions count at the top of the page.

#### Data pattern card

The data pattern card shows you, for a single type of sensitive data, which assets store it and which identities can access it. It has two tabs: **Data** and **Access**.

**Data tab**

The **Data** tab shows where the pattern is stored and how many identities can access each location. It lists the assets that contain the pattern, such as storage buckets, databases, and file shares. For each asset, you can see what and where it is, how its data is classified, and how exposed it is. To find where the pattern is most exposed, look for assets that are open to the world or have open issues, and check how many identities can access them.

Select an asset to open its asset card.

> **Note:** **Note:** The per-asset identity counts don't add up to the pattern's total on the Data Pattern Inventory page. An identity that can access five assets is counted on each of the five asset rows, but only once in the pattern's total.

**Access tab**

The **Access** tab shows who can access the pattern. Use it to review access to a specific type of sensitive data and find identities whose access you should reduce. It lists every identity that can access at least one asset containing the pattern. By default, it is sorted by the number of accessible assets, so the identities with the broadest reach, and the most likely to be over-privileged, appear first. Groups are not listed: their members are listed individually.

For each identity, you can see its type and provider, how much of the pattern's data it can access, and its access levels. Access levels combine the permissions from all of the identity's grants. For example, an identity granted Read directly and Write through a group shows both.

Risk insights flag identities that are MFA Disabled, External, or Guest. These identities are more likely to be compromised or to sit outside your organization's control, which makes their access to sensitive data a higher risk and makes them good candidates for an access review. Insights are shown only when the identity provider supplies this information, so they might not appear for cloud identities such as AWS IAM users or GCP service accounts. An identity without an insight is not necessarily low-risk.

You can also see whether access is granted directly or through a group, which tells you whether to address the identity's own grant or the group that grants it.

Select an identity to open its identity card.

### Enforce least-privilege access to sensitive data

To enforce least-privilege access to a specific type of sensitive data, you can start from where the data is stored or from who can access it.

#### Find where a data pattern is most exposed

Find the assets that store the pattern and are most exposed, so you know where to tighten access first. On the Data Pattern Inventory page:

1. Find the data pattern you want to review, such as Credit Card Number.
2. Select the pattern, and then select the **Data** tab.
3. Look for assets that are open to the world or have open issues, or that many identities can access. These are the assets where the pattern is most exposed.
4. Select an asset to open its asset card and investigate further.

#### Review who can access a data pattern

Review the identities that can access the pattern, and reduce access that isn't needed. On the Data Pattern Inventory page:

1. Find the data pattern you want to review, such as Credit Card Number.
2. Select the pattern, and then select the **Access** tab.
3. Review the identities at the top of the list. These identities can access the most assets containing the pattern.
4. Look for identities flagged as MFA Disabled, External, or Guest.
5. Check whether each identity's access is granted directly or through a group, to decide whether to remove the identity's own grant or review the group that grants it.
6. Select an identity to open its identity card and investigate further.
