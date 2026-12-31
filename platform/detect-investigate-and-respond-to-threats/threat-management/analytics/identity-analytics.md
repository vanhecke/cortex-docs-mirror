# Identity Analytics
> Use Cortex Identity Analytics to identify anomalous user and identity-related behavior.
Applies to: XSIAM CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics, cortex-cloud-runtime-security/threat-management/analytics/identity-analytics

Cortex enables you to investigate suspicious user activity information using Identity Analytics. When enabled, Identity Analytics aggregates and displays user profile information, activity, and issues associated with a user-based Analytics type issue and Analytics BIOC rule.

To easily track the issues and Analytics BIOC rules, Cortex displays an **Identity Analytics** tag in the **Issues** table > **Issue Name** field and **Analytics BIOC Rules** table > **Name** field. In the **Analytics Issue View**, when selecting the **User** node, Cortex details the Active Directory group, organizational unit, role, logins, hosts, alerts, and process executions associated with the user.

To enable Identity Analytics, you must first:

[only XSIAM]

* Set Up Cloud Identity Engine (formerly Directory Sync Services (DSS))
* Activate Cortex XSIAM Analytics

[/only]

[only CLOUD-RT]

* Set Up Cloud Identity Engine (formally Directory Sync Services (DSS))
* Activate Cortex Cloud Analytics

[/only]

After configuring your Cloud Identity Engine instance and Cortex Analytics, select **Settings (**[icon: 403822 spr]**)** → **Configurations** → **Cortex - Analytics**, and in the **Featured in Analytics** section, **Enable** Identity Analytics.
