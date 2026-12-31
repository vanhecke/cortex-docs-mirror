# Inactive AI Agent
Sev: Medium
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: GCLOUD_VERTEX_AI_AIPLATFORM_REASONING_ENGINE
Clouds: GCP
FID: 110000007
FType: AI asset invocation found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/inactive-ai-agent

## Description

The AI agent has not been invoked in the last 30 days, although AI Platform activity is logged for its project. Inactive AI agents keep their identities, permissions, tools, and data connections, which increases the attack surface available to adversaries without delivering business value. Inactive agents should be reviewed and removed if they are no longer needed.
