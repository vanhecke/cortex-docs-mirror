# Content Filter Indirect Attack Blocking Is Disabled

ID: posture/finding-rules-content-filter-indirect-attack-blocking-is-disabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This Azure AI Foundry content filter policy does not have indirect prompt attack blocking enabled. Without this protection, an attacker may embed malicious instructions in external data sources that the model processes, causing it to perform unintended actions or leak sensitive information.
