# Bedrock Agent Missing Prompt Attack Filter
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
FID: 110000016
FType: AI deployment missing prompt attack protection
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/bedrock-agent-missing-prompt-attack-filter

## Description

This AI deployment is missing a content filter to protect against direct prompt attacks. Without this filter, an attacker may craft malicious prompts to manipulate the model's behavior, bypass safety restrictions, or coerce the model into revealing sensitive data.
