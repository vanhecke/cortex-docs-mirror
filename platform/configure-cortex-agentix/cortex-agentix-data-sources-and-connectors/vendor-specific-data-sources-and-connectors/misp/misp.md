# MISP
> Use MISP data for Cortex AgentiX.
Applies to: AGENTIX
Other versions: AGENTIX `../misp.md`; XSIAM `../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/misp.md`; XSIAM `../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/misp/misp.md`
src: cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/misp/misp

**Warning:**
**Important**

[shared B0023 B0026]

MISP (Malware Information Sharing Platform) is an open-source threat intelligence and threat sharing platform. This connector retrieves and ingests threat actor information from the MISP threat actor galaxy, ingests feeds into Cortex Threat Intel Management (TIM) via an MISP instance, and enriches indicators using data from an MISP instance.

[shared B0024]

* [FeedMISPThreatActors](https://xsoar.pan.dev/docs/reference/integrations/feed-misp-threat-actors): Fetches the MISP threat actor galaxy and builds it into Threat Actor indicators in Cortex Threat Intel Management (TIM).
* [MISP Feed](https://xsoar.pan.dev/docs/reference/integrations/misp-feed):
* [MISP V3](https://xsoar.pan.dev/docs/reference/integrations/misp-v3): Malware information sharing platform and threat sharing.

[shared B0025]
