# Cortex XDR Agent temporarily disable protection

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Endpoint and agent management > Cortex XDR Agent temporarily disable protection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-temporarily-disable-protection
Products: cortex-xsiam
Summary: Temporarily disable Cortex XDR agent protections in Cortex XSIAM for troubleshooting, using exceptions, policy changes, or Cytool.
Sometimes you need to bypass protection temporarily, for example to troubleshoot an application conflict. Cortex XSIAM gives you several options, from narrow to broad. Prefer the narrowest option that solves the problem.

| Option | Scope | Where |
| --- | --- | --- |
| Disable Injection and Prevention rule | A specific process, for up to 48 hours | [Add a disable injection and prevention rule](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-injection-and-prevention-rule.md) |
| Disable Prevention rule | Selected modules for matching files or processes. Issues can still be generated. | [Add a disable prevention rule for endpoints](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-prevention-rule-for-endpoints.md) |
| Change the security profile | Set modules to **Report** or **Disabled** for a group of endpoints through policy | Endpoint policy management |
| Local administration on the endpoint | Use the agent CLI (Cytool) on the endpoint to stop protection or change runtime components | Requires the uninstall password |

### Tamper protection

Local changes to the agent, including uninstalling it, stopping it, or using protected Cytool commands, require the **uninstall password**. Set a strong global password in [global agent settings](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/configure-global-agent-settings.md), and override it per Agent Settings profile if needed. Change the default password during onboarding.

> **Warning:** Re-enable protection as soon as troubleshooting is complete. Policy and exception changes made in the console are recorded in the management audit log.

For local commands on each platform, see [Install Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md).
