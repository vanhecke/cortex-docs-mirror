# Verify collector connectivity
> Check collector connection status, investigate errors, and track connectivity changes in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-ingestion, automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/verify-collector-connectivity, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/verify-collector-connectivity, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity, data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

You can verify the connectivity status of a collector instance on the Data Sources & Integrations page. Instances are grouped by integration, and the **Instances Status** column shows icons that summarize the instance statuses for the integration. Click the integration to see details for each individual instance.

[/only]

[only AGENTIX]

You can verify the connectivity status of a collector instance on the Data Sources & Integrations page. Instances are grouped by integration, and the **Instances Status** column shows icons that summarize each integration's instance status. Click the integration to see details for each instance.

[/only]

[only XSIAM AGENTIX]

In addition, Cortex creates Collection health issues if connectivity disruptions occur in your collection integrations, custom collectors, and Marketplace integrations. For more information, see [About health issues](about-health-issues.md).

[/only]

[only XSIAM]

### **Troubleshoot collector errors in Cortex XSIAM**

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

**Troubleshooting collector errors**

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
For more information on troubleshooting data collector applet errors, see Troubleshoot Broker VM applet connectivity.

[/only]

[only AGENTIX]

### **Troubleshooting collector errors in Cortex AgentiX**

[/only]

**Where can I see if I have a connectivity error on a collector instance?**

On the Data Sources & Integrations page, instances in error status display an error icon. Hover over the error icon next to the instance name to see the error message as received from the API.

**Where can I trace the connectivity changes of a collector instance?**

Each status change of an instance is logged in the `collection_auditing` dataset. Querying this dataset can help you see all the connectivity changes of an instance over time, the escalation or recovery of the connectivity status, and the error, warning, and informational messages related to status changes.

[only XDR]

Example 92.

[/only]

This example searches for status changes on Strata IOT integrations:

[only XSIAM AGENTIX]

```sql
dataset = collection_auditing 
|filter collector_type = "STRATA_IOT"
```

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

```programlisting
dataset = collection_auditing 
|filter collector_type = "STRATA_IOT"
```

[/only]

[only XSIAM XDR CLOUD-RT AGENTIX]

**How can I set up correlation rules to trigger collection issues?**

[/only]

[only XSIAM AGENTIX]

Cortex provides OOTB Collection issues that are triggered when a data collector instance is in error status, which means it is disconnected or not sending data. In addition, you can set up your own correlation rules that trigger collection issues for your specific needs. For example, you might want to be notified if a high-profile collector is in warning status so that you can fix the problem and prevent the collector from disconnecting.

Example: Trigger collection issues for warning statuses on the STRATA\_IOT collector

In this example, a correlation rule triggers a Collection issue if an integration of the Strata IOT collector changes to warning status. Any issues will appear on the **Health Issues** page.

[/only]

[only XDR CLOUD-RT]

You can create correlation rules that are based on the fields in the `collection_auditing` dataset.

In this example, a correlation rule triggers an issue if an integration of the Strata IOT collector changes to error status.

[/only]

[only XSIAM XDR CLOUD-RT AGENTIX]

Example XQL:

[/only]

[only XSIAM AGENTIX]

```sql
dataset = collection_auditing 
|filter classification = "Warning" and collector_type = "STRATA_IOT"
```

[/only]

[only XDR CLOUD-RT]

```
dataset = collection_auditing 
|filter classification = "Error" and collector_type = "STRATA_IOT"
```

[/only]

[only XSIAM XDR CLOUD-RT AGENTIX]

Additional fields to specify in the correlation rule:

[/only]

[only XSIAM AGENTIX]

Time Schedule: Hourly
Query time frame: 1 Hour
Issue Suppression: Select **Enable issue suppression**.
Action: Select **Generate issue**.
Issue Domain: Health
Sev: Medium
Cat: Collection
If an issue is triggered, the investigation options in the right-click menu of the **Health Issues** pages are context-specific. Make sure that you specify the relevant issue category.
|

[/only]

[only XDR CLOUD-RT]

Additional fields to specify in the correlation rule:

Time Schedule: Hourly
Query time frame: 1 Hour
Issue Suppression: Select Enable issue suppression.
Action: Select Generate issue.
Sev: Medium
Cat: Collection

[/only]
