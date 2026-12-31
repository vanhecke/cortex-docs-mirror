# Content Filter Jailbreak Protection Is Disabled
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AZURE_AI_FOUNDRY_RAI_POLICIES
Clouds: AZURE
FID: 110000020
FType: Content filter jailbreak protection is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/content-filter-jailbreak-protection-is-disabled

## Description

This Azure AI Foundry content filter policy does not have jailbreak protection enabled. Without jailbreak protection, an attacker may craft prompts designed to override the model's system instructions and safety guidelines, causing it to produce harmful or unauthorized outputs.
