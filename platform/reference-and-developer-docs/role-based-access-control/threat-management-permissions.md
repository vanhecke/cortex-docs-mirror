# Threat Management permissions
> Configure Detection Rules and Threat Intel permissions in Cortex.
Applies to: XSIAM XDR
Other versions: AGENTIX `../../configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/threat-management-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/threat-management-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/threat-management-permissions

Threat Management encompasses Detection rules and threat intelligence capabilities, providing security teams with tools to detect, investigate, and respond to threats.

**Warning:**
### Caution

Threat Intelligence and Detection Rules are interconnected. To allow users to automatically create IOC detection rules from intelligence feeds, you must grant them View/Edit in Detection Rules. When users are reviewing IOC rules, they must have View access to Threat Intelligence to see the actual indicators the rule is matching against

[only XSIAM]

For detailed access guidance, see:

* [Detection Rules permissions](threat-management-permissions/detection-rules-permissions.md)
* [Threat Intelligence permissions](threat-management-permissions/threat-intelligence-permissions~xsiam.md)

[/only]
