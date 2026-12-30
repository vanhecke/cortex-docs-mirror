# Bedrock Agent Missing Prompt Attack Filter

ID: posture/finding-rules-bedrock-agent-missing-prompt-attack-filter
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This AI deployment is missing a content filter to protect against direct prompt attacks. Without this filter, an attacker may craft malicious prompts to manipulate the model's behavior, bypass safety restrictions, or coerce the model into revealing sensitive data.
