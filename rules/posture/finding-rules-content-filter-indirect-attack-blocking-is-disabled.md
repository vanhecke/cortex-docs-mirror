# Content Filter Indirect Attack Blocking Is Disabled
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AZURE_AI_FOUNDRY_RAI_POLICIES
Clouds: AZURE
FID: 110000021
FType: Content filter indirect attack blocking is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/content-filter-indirect-attack-blocking-is-disabled

## Description

This Azure AI Foundry content filter policy does not have indirect prompt attack blocking enabled. Without this protection, an attacker may embed malicious instructions in external data sources that the model processes, causing it to perform unintended actions or leak sensitive information.
