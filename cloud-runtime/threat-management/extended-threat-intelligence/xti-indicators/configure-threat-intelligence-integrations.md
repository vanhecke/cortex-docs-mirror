---
description: >-
  Configure threat intelligence integrations to ingest and enrich XTI
  indicators.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Configure threat intelligence integrations

You can configure threat intelligence integrations to ingest new indicators into XTI or enrich existing indicators. This downloads and installs content packs including threat intelligence feeds such as MITRE ATT\&CK, AlienVault, AWS, and enrichment sources such as VirusTotal and Whois.

Each threat intelligence integration may have unique parameters. Read the documentation for specific integration for more details.

### Parameters applied for data feeds

When configuring a data feed for ingesting new indicators, XTI consumes the following core parameters to govern data flow and trust levels:

* Tags
* TLP (Traffic Light Protocol)
* Feed Fetch Interval
* Source Reliability
* Indicator Reputation
* Bypass Exclusion List

{% hint style="info" %}
The Feed Expiration Policy parameter is currently not supported; instead it defaults to the system expiration policy for the specific indicator type. You can manually override this system default if needed.
{% endhint %}

### Parameters applied for enrichment integrations

When configuring an integration for indicator enrichment, only the Source Reliability parameter is applied. The remaining enrichment settings—such as returning errors, using legacy context, and not using the CLI by default—are currently not consumed by XTI, and are applied by Cortex as usual.

### How to add a threat intelligence integration

To configure a new threat intelligence integration:

1. Navigate to **Settings → Configurations → Threat Intelligence → Data Sources & Integrations**. This page lists all the integrations that can be used with XTI.
2. Click **+ Add New**.
3. Select an integration and configure it by entering the required parameters. Each integration may have parameters unique to that integration. Read the documentation for specific integrations for more details.

**Related links**

Each threat intelligence integration may have unique parameters. Read the documentation for specific integration for more details. For example, if you are integrating Virus Total, see [Virus Total](https://xsoar.pan.dev/docs/reference/integrations/virus-total-api-v3) integration documentation. For a list of the most commonly occurring parameters, see [Configure Threat Intelligence feed integrations](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/configure-threat-intelligence-feed-integrations).
