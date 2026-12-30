# Cortex XDR agent temporarily disable protection

Path: Cortex Cloud Runtime Security > Insights & tips - Cortex Cloud > Endpoint and Cortex XDR agent management > Cortex XDR agent temporarily disable protection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-temporarily-disable-protection
Products: cortex-cloud-runtime, cortex-cloud
Summary: Temporarily disable Cortex XDR agent protections in Cortex Cloud for troubleshooting, using exceptions, policy changes, or Cytool.
Sometimes you need to bypass protection temporarily, for example to troubleshoot an application conflict. Cortex Cloud gives you several options, from narrow to broad. Prefer the narrowest option that solves the problem.

| Option | Scope | Where |
| --- | --- | --- |
| Disable Injection and Prevention rule | A specific process, for up to 48 hours | [Add a disable injection and prevention rule](../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-injection-and-prevention-rule.md) |
| Disable Prevention rule | Selected modules for matching files or processes. Issues can still be generated. | [Add a disable prevention rule for endpoints](../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-prevention-rule-for-endpoints.md) |
| Change the security profile | Set modules to **Report** or **Disabled** for a group of endpoints through policy | Endpoint policy management |
| Local administration on the endpoint | Use the agent CLI (Cytool) on the endpoint to stop protection or change runtime components | Requires the uninstall password |

### Tamper protection

Local changes to the agent, including uninstalling it, stopping it, or using protected Cytool commands, require the **uninstall password**. Set a strong global password in [global agent settings](../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/configure-global-agent-settings.md), and override it per Agent Settings profile if needed. Change the default password during onboarding.

> **Warning:** Re-enable protection as soon as troubleshooting is complete. Policy and exception changes made in the console are recorded in the management audit log.

For local commands on each platform, see the Cytool reference in the Cortex XDR agent documentation.
