# Application Security - Issues permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Cloud Security and Posture Management permissions > Application Security permissions > Application Security - Issues permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/cloud-security-and-posture-management-permissions/application-security-permissions/application-security-issues-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/cloud-security-and-posture-management-permissions/application-security-permissions/application-security-issues-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Application Security issue permissions in Cortex XSIAM.

Issues display security findings discovered across your code repositories, container images, and CI/CD pipelines. To view Issues, go to **Modules** → **Application Security** → **Issues**, and select one of the issues, such as IaC Misconfigurations, vulnerabilities, and Secrets.

- None: No access to Application Security Issues. — SOC Tier-1 Analyst: Focus on issue triage and initial case response. Application Security findings are not part of their primary workflow.
- View: SOC Tier-2 and 3 Analysts: SOC Tier-2 analysts may need to investigate code-related cases or correlate AppSec findings with security issues.
- View: Threat Hunter: Needs to correlate code-level findings with threat intelligence and attack patterns.
- View/Edit: Full access to manage and remediate issues. Includes all View capabilities plus: change issue status, assign issues, create exclusions, trigger remediation, perform bulk operations, and add comments. — Security Engineer: Responsible for triaging, assigning, and remediating AppSec issues.

**Required and recommended permissions**

Consider adding the following permissions:

- Query Center: View: Recommended. Run XQL queries on issue data for advanced investigation.
- Query Center: View/Edit: Recommended. Execute custom queries against AppSec issue datasets.
- Cases & Issues: View: Recommended. Link AppSec issues to incident cases for correlation.
- Cases & Issues: View/Edit: Recommended. Create incident cases directly from AppSec issues.
- Dashboards: Enabled — View AppSec issue summary widgets on dashboards.
