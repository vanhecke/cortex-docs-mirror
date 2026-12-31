# Agent without Authentication
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT; SALESFORCE_AGENTFORCE_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-without-authentication-7a1612aa-4451-437e-8369-48640d52aa51

## Description

We've identified an agent that currently operates without any configured authentication mechanism. This lack of authentication presents a critical vulnerability, leaving the agent and potentially the applications it connects to exposed to unauthorized access and manipulation.

## Remediation

Remediation Instructions: Navigate to the agent's management page. Select the affected agent. Open the agent's security or authentication settings. Enable an authentication mechanism for the agent. Save and publish the updated agent configuration.
