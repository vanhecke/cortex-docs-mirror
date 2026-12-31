# AI Deployment Missing Jailbreak Protection
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AZURE_AI_FOUNDRY_DEPLOYMENT; AZURE_OPEN_AI_DEPLOYMENT
Clouds: AZURE
FID: 110000015
FType: AI deployment missing jailbreak protection
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ai-deployment-missing-jailbreak-protection

## Description

This AI deployment is missing a content filter to protect against jailbreak attempts. Without this filter, an attacker may craft prompts designed to override the model's system instructions and safety guidelines, causing it to produce harmful or unauthorized outputs.
