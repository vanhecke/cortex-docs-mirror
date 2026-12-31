# Overview of the Issues page
> Review and prioritize Cortex issues from the Issues page.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/overview-of-the-issues-page, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/overview-of-the-issues-page, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/overview-of-the-issues-page, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/overview-of-the-issues-page

[only XSIAM]

The **Issues** page consolidates all non-informational issues from your detection sources in Cortex XSIAM. By default, the **Issues** page displays the security issues received over the last seven days. To access the **Issues** page, go to Cases & Issues → Issues.

[/only]

[only XDR]

**Overview of the Issues page**

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

The **Issues** page consolidates all non-informational issues from your detection sources. By default, the **Issues** page displays the security issues received over the last seven days. To access the **Issues** page, go to Cases & Issues → Issues.

[/only]

[only XSIAM XDR AGENTIX]

Each issue is linked to one or more cases. A case provides the full story of a problem by linking related issues, assets, and artifacts in one place. To make sure that you understand the full picture of how an issue fits into the bigger picture, we recommend that you start your investigation from the **Cases** page. You can see the issues linked to a case in the **Issues & Insights** tab of the selected case. Click on an issue to open the Issue card. For more information, see [Issue card](issue-card~xsiam.md).

[/only]

[only XSIAM AGENTIX]

For issues associated with the Health domain, these issues are not linked to cases and should be investigated individually. You can also see Health domain issues on the **Health Issues** page. For more information, see [About health issues](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/about-health-issues.md).

[/only]

[only XDR]

For issues associated with the Health domain, these issues are not linked to cases and should be investigated individually. You can also see Health domain issues on the **Health Issues** page. For more information, see About health issues.

[/only]

[only CLOUD-PM CLOUD-RT]

Each issue is linked to one or more cases. A case provides the full story of a problem by linking related issues, assets, and artifacts in one place. To make sure that you understand the full picture of how an issue fits into the bigger picture, we recommend that you start your investigation from the **Cases** page. You can see the issues linked to a case in the **Issues & Insights** tab of the selected case.

For issues associated with the Health domain, these issues are not linked to cases and should be investigated individually. You can also see Health domain issues on the **Health Issues** page.

[/only]

**Note:**
Every 12 hours, the system enforces a cleanup policy to remove the oldest issues once the maximum limit is exceeded. The default issue retention period in Cortex is 186 days.

[only XSIAM]

### **Saved table views**

On the **Issues** page, you can change the displayed information by changing the table view. When you open the page, the **Security Domain** table view is displayed. Click the displayed table view to see your predefined and custom table views. You can create custom table views from scratch or by editing the predefined options.

[icon: Saved views]

[/only]

**Standardized format of user names in issues**

[only XSIAM]

Names of users are processed and displayed the in the following standardized format, also termed “normalized user”.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

Cortex processes and displays the names of users in the following standardized format, also termed “normalized user”.

[/only]

_**`<company domain>`**_**`\`**_**`<username>`**_

[only XSIAM XDR AGENTIX]

As a result, any issue triggered based on network, authentication, or login events displays the **User Name** in the standardized format in the **Issues** and **Cases** pages. This impacts every issue for Cortex Analytics and Cortex Analytics BIOC, including Correlation, BIOC, and IOC issues triggered on one of these event types.

[/only]

[only CLOUD-PM CLOUD-RT]

As a result, any issue triggered based on network, authentication, or login events displays the **User Name** in the standardized format in the **Issues** and **Cases** pages.

[/only]

**Deduplicated FW issues**

To reduce noise in your environment, if firewall issues with the same name and host are raised within 24 hours, the issues are deduplicated. A label indicates the number of deduplicated issues up to 1,000 issue counts, larger quantities display as 1000+.

[only XSIAM XDR AGENTIX]

For more information, see [Issue deduplication](issue-deduplication.md).

[/only]

[only XSIAM XDR]

**Featured fields**

You can highlight issues that are important to you by tagging speciﬁc issue attributes, such as host names, user names, IP addresses, and Active Directory, as featured fields. This can help you track issues. For more information, see [Create a featured field](issue-investigation-actions/create-a-featured-field.md).

[/only]

**Issue fields**

To see a full list of issue fields and descriptions, run the following query in **XQL Search**:

```programlisting
datamodel dataset = issues
```
