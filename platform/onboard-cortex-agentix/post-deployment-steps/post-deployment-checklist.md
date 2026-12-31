# Post-deployment checklist
> Complete your Cortex AgentiX post-deployment checklist for automations, integrations, users, dashboards, engines, and security settings.
Applies to: AGENTIX
src: cortex-agentix/onboard-cortex-agentix/post-deployment-steps/post-deployment-checklist

Use this Cortex AgentiX post-deployment checklist to complete your security operations setup. Start with essential configuration tasks, then configure integrations, dashboards, engines, and security settings.

Cortex AgentiX post-deployment checklist

### Initial post-deployment setup

Complete these initial Cortex AgentiX configuration tasks to begin security operations.

| Action | Details | See More |
|---|---|---|
| Configure automations | Review the different types of automations (playbooks and scripts) and apply automation rules to your use case. | [Create an automation rule](../../configure-cortex-xsiam/automations/create-an-automation-rule.md) |
| Review cases and issues | Review cases and issues to validate your security operations workflow.
Start with WildFire testing to confirm that security controls and sandbox integrations work as expected.
| [Investigate cases](../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases.md)
[Investigate issues](../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues.md)
|

### Advanced post-deployment configuration

Complete these advanced tasks to extend your Cortex AgentiX deployment.

| Action | Details | See More |
|---|---|---|
| Set up relevant integrations | Install essential content packs (for example, common security use cases or SOAR playbook) and configure relevant integrations, either from the Data Sources catalog or from Marketplace.
If your use case is not in the Data Sources catalog, you can install content from Marketplace. For example, if you require content packs such as Phishing and Malware, you need to download the pack from Marketplace and configure the integration. The Data Sources catalog includes the most used data sources to help you onboard.
| [Install and configure content](../deployment-steps/install-and-configure-content.md) |
| Update users and roles | Review and configure users, roles, and user groups as required. Each role extends specific privileges to users. The way you configure administrative access depends on your organization's security requirements. Use roles to assign specific access privileges to administrative user accounts. | [Set up users and roles](set-up-users-and-roles.md) |
| Dashboards | Review and configure dashboards and ensure you can visualize activity from your active integrations. | [About dashboards](../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports.md) |
| Server and security settings | Customize and configure Cortex AgentiX for a more personalized user experience:

- Server settings, such as the timezone, the timestamp format, password protection, and custom logos for communication task emails.

- Security settings, such as allowed domains, allowed sessions, and user expiration.

| [Configure server settings](../../onboard-cortex-xsiam/post-deployment/configure-server-settings.md)
[Configure security settings](configure-security-settings.md)
|
| Set up and deploy an engine | Deploy an engine if you have specific automation and feed integrations, scripts, or playbooks that execute actions or fetch data directly from resources within your internal network (for example, querying an on-prem Active Directory, isolating a machine via a local tool).
An engine is a proxy server application that is installed on a remote machine, enabling communication between the remote machine and the Cortex XSIAM tenant. You can run playbooks, scripts, commands, and integrations on the remote machine, and the results are returned to the tenant.
| [Set up an engine](set-up-an-engine.md) |
| Log forwarding | Set up sending logs to an external service, such as a Slack channel or an email distribution list. | [Log forwarding](log-forwarding.md) |
