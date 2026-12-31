# Gemini Enterprise Agent without Platform Guard
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GEMINI_ENTERPRISE_AGENT
FID: 180000012
FType: Agent platform guard is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/gemini-enterprise-agent-without-platform-guard-gemini-enterprise-agent-f7d4e2b1

## Description

We've identified an agent that does not have an agent platform guard enabled. Platform guards provide a critical layer of protection by inspecting and filtering prompts and responses for harmful content, prompt injection attacks, and sensitive data leakage. Without it, the agent is exposed to adversarial inputs and uncontrolled data disclosure.

## Remediation

NA
