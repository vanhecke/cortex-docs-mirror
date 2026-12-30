# AI Deployment Missing Indirect Prompt Attack Protection

ID: posture/finding-rules-ai-deployment-missing-indirect-prompt-attack-protection
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This AI deployment is missing a content filter to protect against indirect prompt attacks. Without this filter, an attacker may embed malicious instructions in external data sources that the model processes, causing it to perform unintended actions or leak sensitive information.
