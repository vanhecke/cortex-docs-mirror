# MITRE ATT&CK mapping

Path: Cortex Cloud Posture Management > Insights & tips - Cortex Cloud > Detection engineering and threat intelligence > MITRE ATT&CK mapping
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/mitre-att-and-ck-mapping
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn how Cortex Cloud Posture Management maps detections to MITRE ATT&CK and helps measure coverage gaps.
# MITRE ATT\&CK mapping

Cortex Cloud maps detections to the MITRE ATT\&CK framework, so you can understand attacker intent and measure your coverage.

### How mapping works

* Prebuilt detections, including analytics detectors, BIOCs, and agent protection modules, are mapped to MITRE ATT\&CK tactics and techniques by Palo Alto Networks.
* When you create a BIOC or correlation rule, you can add your own MITRE mapping.
* Cases and issues show the tactics and techniques of the behaviors they contain. See [MITRE ATT\&CK tactics and techniques](../../cases-and-issues/analyze-and-resolve-cases/analyze-case-details/mitre-att-and-ck-tactics-and-techniques.md).

### Review coverage

The **MITRE ATT\&CK Framework Coverage** dashboard shows detection rules and protection modules mapped against the matrix, the number of rules for each tactic, and the status of the contributing data sources. Select a tactic or technique to see the available prevention and detection methods. For reports, add the **MITRE Coverage Report** widget.

### Use MITRE in threat hunting

Use the coverage dashboard to find techniques with little coverage, then hunt for them with XQL and turn successful queries into correlation rules. See Custom detection rules.
