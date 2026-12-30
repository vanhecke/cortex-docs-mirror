# View Agents with no guardrails

Path: Cortex XSIAM Documentation > Cloud Security > Cloud SaaS Security > SaaS AI Security > Manage SaaS AI > View Agents with no guardrails
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/cortex-cloud-saas-security/saas-ai-agent-security/manage-saas-ai-agents/view-agents-with-no-guardrails
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/saas-security/saas-security/saas-ai-agent-security/manage-saas-ai-agents/view-agents-with-no-guardrails
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/saas-security/saas-security/saas-ai-agent-security/manage-saas-ai-agents/view-agents-with-no-guardrails
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Learn more about how to detect AI Agents with no guardrails.

AI guardrails are safeguards that help ensure that your organization is in compliance with evolving data privacy and AI safety regulations. They help ensure that your workflows and systems operate safely, responsibly, and within defined boundaries.\
\
SaaS AI helps you detect agents in your cloud environment that maybe operating without any guardrails in place. Follow the steps below to use the no guardrails detector:

1. Navigate to **Home > Cases & Issues > Issues > All Issues**. Click on the available Filters to select Name Contains guardrail from the dropdown.
2. Click on an Issue from the filtered list to see more details about the agent or agent tools generating the missing guardrails issue.
3. In the Issue details view, confirm that Missing guardrails are listed under Evidence.
4. Click on **Assets > View Asset Data** to open the assets data side-panel and inspect the Assets JSON and identify the missing guardrails.
5. In the Issue Details view select **Resolution** to view available Remediation Actions to resolve the missing guardrails issue.
