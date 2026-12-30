# AI Deployment Missing Jailbreak Protection

ID: posture/finding-rules-ai-deployment-missing-jailbreak-protection
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This AI deployment is missing a content filter to protect against jailbreak attempts. Without this filter, an attacker may craft prompts designed to override the model's system instructions and safety guidelines, causing it to produce harmful or unauthorized outputs.
