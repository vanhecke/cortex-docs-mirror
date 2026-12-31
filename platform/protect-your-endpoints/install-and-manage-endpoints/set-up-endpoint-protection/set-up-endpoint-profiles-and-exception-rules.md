# Set up endpoint profiles and exception rules
> Configure endpoint security profiles and exception rules for your environment.
Applies to: XDR
Other versions: CLOUD-RT `../../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules.md`; XSIAM `../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules.md`
src: cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules

Cortex XDR provides default security profiles that you can use out-of-the-box to immediately begin protecting your endpoints from threats. These profiles are applied to endpoints by mapping them to policies, and then mapping the policies to endpoints.

While security rules enable you to block or allow files to run on your endpoints, security profiles help you customize and reuse settings across different groups of endpoints. When the Cortex XDR agent detects behavior that matches a rule defined in your security policy, the Cortex XDR agent applies the security profile that is attached to the rule for further inspection.

**Note:**
Profiles associated with one or more targets that are beyond the scope of your defined user permissions are locked, and cannot be edited.

### Agent types and profile tabs

Some profiles have a separate tab for each agent type: **Standard**, **Cloud Optimized**, and **Targeted**. You apply one profile to all the endpoints in a policy, and the agent on each endpoint uses only the settings on the tab for its agent type. Each tab shows only the settings that the agent type supports.

Standard agents use the settings from all the profiles in their policy. Cloud Optimized and Targeted agents use settings only from the profiles that have a tab for their agent type, as shown in the following table.

| Profile | Cloud Optimized tab | Targeted tab |
|---|---|---|
| Agent Settings | Linux | Windows, macOS, Linux |
| Identity | — | Windows |
| Malware | Linux | — |
| Exploit | Linux | — |
| Restrictions | — | — |

Exceptions profiles don't have tabs. The exceptions in a profile apply to all agent types.

**Note:**
On a Cortex AES tenant, you can create only Agent Settings profiles. All endpoints on a Cortex AES tenant run the Targeted agent type, so their agents use the settings on the Targeted tab.
