# Enable AI
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002567
FType: AI is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-ai

## Description

It allows users in the account to use AI to generate subtasks. If enabled, your card data is securely sent to a third-party AI service (Azure OpenAI by Microsoft). As per Microsoft's guidelines, your data is kept private, it is never shared, and is never used to train their AI models. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Enable AI' section. Toggle the 'Enable AI' to the suggested value.
