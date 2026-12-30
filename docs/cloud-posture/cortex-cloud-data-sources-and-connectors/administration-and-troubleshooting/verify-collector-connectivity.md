# Verify collector connectivity

Path: Cortex Cloud Posture Management > Cortex Cloud Data Sources and Connectors > Administration and troubleshooting > Verify collector connectivity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/verify-collector-connectivity
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-posture, cortex-cloud
Summary: Verify collector connectivity in Cortex Cloud Posture Management.

You can verify the connectivity status of a collector instance on the Data Sources & Integrations page. Instances are grouped by integration, and the **Instances Status** column shows icons that summarize the instance statuses for the integration. Click the integration to see details for each individual instance.

**Troubleshooting collector errors**

> **Note:** ### Note
>
> **Note:** For more information on troubleshooting data collector applet errors, see Troubleshoot Broker VM applet connectivity.

**Where can I see if I have a connectivity error on a collector instance?**

On the Data Sources &amp; Integrations page, instances in error status display an error icon. Hover over the error icon next to the instance name to see the error message as received from the API.

<details>

<summary>Where can I trace the connectivity changes of a collector instance?</summary>

Each status change of an instance is logged in the `collection_auditing` dataset. Querying this dataset can help you see all the connectivity changes of an instance over time, the escalation or recovery of the connectivity status, and the error, warning, and informational messages related to status changes.

This example searches for status changes on Strata IOT integrations:

```programlisting
dataset = collection_auditing 
|filter collector_type = "STRATA_IOT"
```

</details>
