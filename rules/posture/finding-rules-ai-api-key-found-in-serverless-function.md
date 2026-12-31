# AI API Key Found in Serverless Function
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
FID: 110000003
FType: AI API key found in serverless function
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ai-api-key-found-in-serverless-function

## Description

This serverless function stores an AI provider API key in its environment variables, where it can be exposed to anyone with access to the function's configuration.
