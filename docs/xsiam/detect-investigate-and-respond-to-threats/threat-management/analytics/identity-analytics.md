# Identity Analytics

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Analytics > Identity Analytics
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics
Products: cortex-xsiam
Summary: Use Cortex XSIAM Identity Analytics to identify anomalous user and identity-related behavior.
Cortex XSIAM enables you to investigate suspicious user activity information using Identity Analytics. When enabled, Identity Analytics aggregates and displays user profile information, activity, and issues associated with a user-based Analytics type issue and Analytics BIOC rule.

To easily track the issues and Analytics BIOC rules, Cortex XSIAM displays an **Identity Analytics** tag in the **Issues** table > **Issue Name** field and **Analytics BIOC Rules** table > **Name** field. In the **Analytics Issue View**, when selecting the **User** node, Cortex XSIAM details the Active Directory group, organizational unit, role, logins, hosts, alerts, and process executions associated with the user.

To enable Identity Analytics, you must first:

* Set Up Cloud Identity Engine (formerly Directory Sync Services (DSS))
* Activate Cortex XSIAM Analytics

After configuring your Cloud Identity Engine instance and Cortex XSIAM Analytics, select **Settings (**[image: 403822_spr.png]**)** → **Configurations** → **Cortex XSIAM - Analytics**, and in the **Featured in Analytics** section, **Enable** Identity Analytics.
