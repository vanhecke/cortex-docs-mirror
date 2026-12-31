# AI Deployment Missing Indirect Prompt Attack Protection
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AZURE_AI_FOUNDRY_DEPLOYMENT; AZURE_OPEN_AI_DEPLOYMENT
Clouds: AZURE
FID: 110000014
FType: AI deployment missing indirect prompt attack protection
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ai-deployment-missing-indirect-prompt-attack-protection

## Description

This AI deployment is missing a content filter to protect against indirect prompt attacks. Without this filter, an attacker may embed malicious instructions in external data sources that the model processes, causing it to perform unintended actions or leak sensitive information.
