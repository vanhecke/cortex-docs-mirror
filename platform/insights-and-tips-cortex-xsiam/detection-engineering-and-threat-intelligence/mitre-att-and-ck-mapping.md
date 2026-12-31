# MITRE ATT&CK mapping
> Learn how Cortex maps detections to MITRE ATT&CK and helps measure coverage gaps.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/mitre-att-and-ck-mapping, cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/mitre-att-and-ck-mapping, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/mitre-att-and-ck-mapping, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/detection-engineering-and-threat-intelligence/mitre-att-and-ck-mapping

Cortex maps detections to the MITRE ATT\&CK framework, so you can understand attacker intent and measure your coverage.

### How mapping works

[only XSIAM CLOUD-PM CLOUD-RT]

* Prebuilt detections, including analytics detectors, BIOCs, and agent protection modules, are mapped to MITRE ATT\&CK tactics and techniques by Palo Alto Networks.
* When you create a BIOC or correlation rule, you can add your own MITRE mapping.
* Cases and issues show the tactics and techniques of the behaviors they contain. See [MITRE ATT\&CK tactics and techniques](../../detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/analyze-case-details/mitre-att-and-ck-tactics-and-techniques.md).

[/only]

[only XDR]

* Prebuilt detections, including analytics detectors, BIOCs, and agent protection modules, are mapped to MITRE ATT\&CK tactics and techniques by Palo Alto Networks.
* When you create a BIOC or correlation rule, you can add your own MITRE mapping.
* Cases and issues show the tactics and techniques of the behaviors they contain. See MITRE ATT\&CK tactics and techniques.

[/only]

### Review coverage

[only XSIAM CLOUD-RT]

The **MITRE ATT\&CK Framework Coverage** dashboard shows detection rules and protection modules mapped against the matrix, the number of rules for each tactic, and the status of the contributing data sources. Select a tactic or technique to see the available prevention and detection methods. For reports, add the **MITRE Coverage Report** widget. See [Review MITRE ATT\&CK framework coverage](../../detect-investigate-and-respond-to-threats/threat-management/analytics/review-mitre-att-and-ck-framework-coverage.md).

[/only]

[only XDR]

The **MITRE ATT\&CK Framework Coverage** dashboard shows detection rules and protection modules mapped against the matrix, the number of rules for each tactic, and the status of the contributing data sources. Select a tactic or technique to see the available prevention and detection methods. For reports, add the **MITRE Coverage Report** widget. See Review MITRE ATT\&CK framework coverage.

[/only]

[only CLOUD-PM]

The **MITRE ATT\&CK Framework Coverage** dashboard shows detection rules and protection modules mapped against the matrix, the number of rules for each tactic, and the status of the contributing data sources. Select a tactic or technique to see the available prevention and detection methods. For reports, add the **MITRE Coverage Report** widget.

[/only]

### Use MITRE in threat hunting

[only XSIAM]

Use the coverage dashboard to find techniques with little coverage, then hunt for them with XQL and turn successful queries into correlation rules. See [Custom detection rules](custom-detection-rules.md).

[/only]

[only XDR CLOUD-RT]

Use the coverage dashboard to find techniques with little coverage, then hunt for them with XQL and turn successful queries into correlation rules.

[/only]

[only CLOUD-PM]

Use the coverage dashboard to find techniques with little coverage, then hunt for them with XQL and turn successful queries into correlation rules. See Custom detection rules.

[/only]
