---
description: >-
  Learn how Cortex XSIAM maps detections to MITRE ATT&CK and helps measure
  coverage gaps.
---

# MITRE ATT\&CK mapping

Cortex XSIAM maps detections to the MITRE ATT\&CK framework, so you can understand attacker intent and measure your coverage.

### How mapping works

* Prebuilt detections, including analytics detectors, BIOCs, and agent protection modules, are mapped to MITRE ATT\&CK tactics and techniques by Palo Alto Networks.
* When you create a BIOC or correlation rule, you can add your own MITRE mapping.
* Cases and issues show the tactics and techniques of the behaviors they contain. See [MITRE ATT\&CK tactics and techniques](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/analyze-case-details/mitre-att-and-ck-tactics-and-techniques).

### Review coverage

The **MITRE ATT\&CK Framework Coverage** dashboard shows detection rules and protection modules mapped against the matrix, the number of rules for each tactic, and the status of the contributing data sources. Select a tactic or technique to see the available prevention and detection methods. For reports, add the **MITRE Coverage Report** widget. See [Review MITRE ATT\&CK framework coverage](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/review-mitre-att-and-ck-framework-coverage).

### Use MITRE in threat hunting

Use the coverage dashboard to find techniques with little coverage, then hunt for them with XQL and turn successful queries into correlation rules. See [Build custom detection logic](broken-reference).
