# Add a disable injection and prevention rule

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up exception profiles and rules > Add a disable injection and prevention rule
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-injection-and-prevention-rule
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-injection-and-prevention-rule
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-disable-injection-and-prevention-rule
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Add Cortex XSIAM rules that disable injection and prevention for selected processes.

You can generate a temporary exception to bypass a process from prevention modules and injections. You can specify paths, or command line, from both prevention and injection. This may be useful when you have processes that are essential to your organization and must not be terminated. Cortex XSIAM still generates issues from data collections.

> **Note:** ### Important
>
> **Note:** * Exceptions are limited up to 48 hours.
> * Consider the consequences of disabling a prevention rule before you add the exception and monitor it over time.
> **Note:** * You can only apply a Disable Prevention Rule to agents version 7.9 and later.

1. Select **Settings** → **Exception Configuration** → **Disable Injection and Prevention**.
2. Click **+Add Injection Rule**.
3. Specify a rule name and an optional description.
4. Select the platform. To cover all your endpoints, you can prevent different exception rules per platform.
5. Add the **Process Name** , and specify the **Path** to bypass.
6. Select the time limit for the exception rule.
7. Select the **Scope** for the rule. If you want to apply the rule to only specific **Exception Profiles**, select them from the list.
8. Enable the rule.
9. Click **Yes**, to confirm that you acknowledge that the selected rules will be disabled.
