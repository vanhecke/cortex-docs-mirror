# Splunk Automation and Collection
> Configure Splunk automation and collection for Cortex.
Applies to: XSIAM CLOUD-PM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/splunk/splunk-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/splunk/splunk-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/splunk/splunk-automation-and-collection

**Warning:**
**Important**

[only XSIAM AGENTIX]

[shared B0037]

[/only]

[only CLOUD-PM]

[shared B0038]

[/only]

Run queries on Splunk servers and fetch events from both Splunk Enterprise Security (ES) and non-ES environments. SplunkPy fetches notable events (for Splunk ES up to 8.1) and SplunkPy v2 fetches Findings and Investigations (for Splunk ES 8.2 and higher), enriching them with Asset, Identity, and Drilldown data and supporting bi-directional mirroring between Splunk and Cortex.

[shared B0024]

[only XSIAM]

* [SplunkPy](https://xsoar.pan.dev/docs/reference/integrations/splunk-py): Run queries on Splunk and fetch Notable Events (Splunk ES versions up to 8.2). This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [SplunkPy v2](https://xsoar.pan.dev/docs/reference/integrations/splunk-py-v2): Run queries on Splunk and fetch Splunk ES Findings and Investigations (Splunk ES 8.2+). This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* SplunkPyPreRelease: Runs queries on Splunk servers. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[only CLOUD-PM]

* [SplunkPy](https://xsoar.pan.dev/docs/reference/integrations/splunk-py): Run queries on Splunk and fetch Notable Events (Splunk ES versions up to 8.2). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [SplunkPy v2](https://xsoar.pan.dev/docs/reference/integrations/splunk-py-v2): Run queries on Splunk and fetch Splunk ES Findings and Investigations (Splunk ES 8.2+). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [SplunkPy](https://xsoar.pan.dev/docs/reference/integrations/splunk-py): Run queries on Splunk and fetch Notable Events (Splunk ES versions up to 8.2). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [SplunkPy v2](https://xsoar.pan.dev/docs/reference/integrations/splunk-py-v2): Run queries on Splunk and fetch Splunk ES Findings and Investigations (Splunk ES 8.2+). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* SplunkPyPreRelease: Runs queries on Splunk servers. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[shared B0025]
