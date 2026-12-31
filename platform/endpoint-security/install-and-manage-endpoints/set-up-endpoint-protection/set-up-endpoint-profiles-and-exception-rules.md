# Set up endpoint profiles and exception rules
Applies to: CLOUD-RT
Other versions: XDR `../../../protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules.md`; XSIAM `../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules.md`
src: cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules

Cortex Cloud provides default security profiles that you can use out-of-the-box to immediately begin protecting your endpoints from threats. These profiles are applied to endpoints by mapping them to policies, and then mapping the policies to endpoints.

While security rules enable you to block or allow files to run on your endpoints, security profiles help you customize and reuse settings across different groups of endpoints. When the Cortex XDR agent detects behavior that matches a rule defined in your security policy, the Cortex XDR agent applies the security profile that is attached to the rule for further inspection.

Linux Agent Settings, Malware, and Exploit profiles have a **Cloud Optimized** tab for agents installed with the Cloud Optimized agent type. Cloud Optimized agents apply the settings on the Cloud Optimized tab, and all other agents apply the settings on the **Standard** tab. You configure each tab separately. For more information about agent types, see [Install and manage endpoints](../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints.md).

**Note:**
Profiles associated with one or more targets that are beyond the scope of your defined user permissions are locked, and cannot be edited.
