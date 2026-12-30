# Prebuilt detections by data source

Path: Cortex XDR Documentation > Insights & tips - Cortex XDR > Detection engineering and threat intelligence > Prebuilt detections by data source
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/prebuilt-detections-by-data-source
Products: cortex-xdr
Summary: Explore Cortex XDR prebuilt detections by data source and review detection coverage in your tenant.
Cortex XDR includes a large, continuously updated library of prebuilt detections, including analytics detectors, analytics BIOCs, and correlation rules. Palo Alto Networks adds and tunes detections in content updates, so the count for each data source changes over time.

### See the detections for a data source

The [Analytics alerts reference](https://cortex-docs.paloaltonetworks.com/analytics-alerts/cortex-analytics-alert-reference) lists every analytics detection, organized two ways:

* [Alerts by data source](https://cortex-docs.paloaltonetworks.com/analytics-alerts/alerts-by-data-source): for example, Cortex XDR agent, AWS, Azure, and GCP audit logs, Okta, Microsoft Entra ID, Microsoft 365, Google Workspace, Palo Alto Networks firewalls, and third-party firewalls and VPNs.
* [Alerts by name](https://cortex-docs.paloaltonetworks.com/analytics-alerts/alerts-by-name): each entry describes the activity, required data sources, MITRE ATT\&CK mapping, and learning requirements.

### See coverage in your tenant

The **MITRE ATT\&CK** coverage dashboard shows the detection rules and protection modules that apply to your tenant, mapped to tactics and techniques, together with the status of the contributing data sources. See [Review MITRE ATT\&CK framework coverage](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/threat-management/analytics/review-mitre-att-and-ck-framework-coverage).

> **Note:** A data source with **active** status doesn't mean that every related detector is active. Some detectors need specific fields, log types, or learning periods.
