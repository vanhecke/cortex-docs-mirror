---
description: >-
  Investigate suspicious user activity with Identity Analytics profiles, issues,
  and BIOCs.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Identity Analytics

Cortex Cloud enables you to investigate suspicious user activity information using Identity Analytics. When enabled, Identity Analytics aggregates and displays user profile information, activity, and issues associated with a user-based Analytics type issue and Analytics BIOC rule.

To easily track the issues and Analytics BIOC rules, Cortex Cloud displays an **Identity Analytics** tag in the **Issues** table > **Issue Name** field and **Analytics BIOC Rules** table > **Name** field. In the **Analytics Issue View**, when selecting the **User** node, Cortex Cloud details the active directory group, organizational unit, role, logins, hosts, alerts, and process executions associated with the user.

To enable Identity Analytics, you must first:

* Set Up Cloud Identity Engine (formally Directory Sync Services (DSS))
* Activate Cortex Cloud Analytics

After configuring your Cloud Identity Engine instance and Cortex Cloud Analytics, select **Settings (**![403822\_spr.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-815034b52feae75eb9d9eda9624f792871a6285b%2F0c18f4123ddc2dd785e1bb5b02b1bb604d2bf5730d312da4aa43ee3a67c77aca.png?alt=media\&token=f97632f6-2090-47ab-b980-9f4f493cb1a4)**)** → **Configurations** → **Cortex Cloud - Analytics**, and in the **Featured in Analytics** section, **Enable** Identity Analytics.
