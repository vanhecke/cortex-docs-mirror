# Threat intel investigation through XQL
> Query XTI indicators, threat objects, and their relationships using Cortex Query Language.
Applies to: XSIAM XDR CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/threat-intel-investigation-through-xql, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/threat-intel-investigation-through-xql, cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/threat-intel-investigation-through-xql, cortex-agentix/detect-investigate-and-respond-to-threats/extended-threat-intelligence/threat-intel-investigation-through-xql

XTI is integrated into the Cortex Query Language (XQL) system, empowering you to create investigations and hunt queries using the full depth of the XTI intelligence library.

You can query threat intel indicators and threat objects through the XQL Search Portal by navigating to **Investigation & Response → Search → XQL Search**.

The following threat intel XQL datasets are available:

| Dataset name | Description |
|---|---|
| **Dataset name** | **Description** |
| _threat_intel_indicators_ | Contains all active threat intel indicators with their attributes. |
| _threat_intel_threat_actors_ | Contains all threat intel actors with their attributes. |
| _threat_intel_malware_ | Contains all threat intel malware families with their attributes. |
| _threat_intel_relationships_ | Describes associations between threat objects (threat actors, malware families) and indicators. |
| _issue_to_indicator_ | Correlates threat intel data with issues data. |

Select the **Schema** tab to see all fields available for each dataset.

**Note:**
Because XTI datasets are holistic, stateful representations rather than time-bound logs, the Time frame filter is disabled for these datasets.

**Related links**

[only XSIAM XDR AGENTIX]

For general information about XQL, see [Cortex XQL](../../../reference-and-developer-docs/cortex-agentix-xql~xsiam.md).

[/only]

[only CLOUD-RT]

For general information about XQL, see Cortex Cloud XQL.

[/only]

## Using XTI datasets in correlation rules

Using XTI datasets in correlation rules is not supported. Contact Palo Alto Networks if you have any questions.
