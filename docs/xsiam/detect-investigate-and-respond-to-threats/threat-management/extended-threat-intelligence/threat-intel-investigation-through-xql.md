# Threat intel investigation through XQL

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Extended Threat Intelligence > Threat intel investigation through XQL
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/threat-intel-investigation-through-xql
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/threat-intel-investigation-through-xql
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Query XTI indicators, threat objects, and their relationships using Cortex Query Language.

XTI is integrated into the Cortex Query Language (XQL) system, empowering you to create investigations and hunt queries using the full depth of the XTI intelligence library.

You can query threat intel indicators and threat objects through the XQL Search Portal by navigating to **Investigation & Response → Search → XQL Search**.

The following threat intel XQL datasets are available:

| Dataset name | Description |
| --- | --- |
| **Dataset name** | **Description** |
| *threat_intel_indicators* | Contains all active threat intel indicators with their attributes. |
| *threat_intel_threat_actors* | Contains all threat intel actors with their attributes. |
| *threat_intel_malware* | Contains all threat intel malware families with their attributes. |
| *threat_intel_relationships* | Describes associations between threat objects (threat actors, malware families) and indicators. |
| *issue_to_indicator* | Correlates threat intel data with issues data. |

Select the **Schema** tab to see all fields available for each dataset.

> **Note:** Because XTI datasets are holistic, stateful representations rather than time-bound logs, the Time frame filter is disabled for these datasets.

**Related links**

For general information about XQL, see [Cortex XSIAM XQL](../../../reference-and-developer-docs/cortex-agentix-xql.md).

## Using XTI datasets in correlation rules

Using XTI datasets in correlation rules is not supported. Contact Palo Alto Networks if you have any questions.
