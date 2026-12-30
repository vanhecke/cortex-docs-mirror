# Add a legacy exception rule for endpoints

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up exception profiles and rules > Add a legacy exception rule for endpoints
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-legacy-exception-rule-for-endpoints
Products: cortex-xsiam
Summary: Add Cortex XSIAM legacy exception rules for endpoint compatibility requirements.
Legacy Exception rules enable you to configure an exception to prevention and protection modules on endpoints for selected profiles.

Items included in allow lists may continue to generate Cortex XSIAM security events. If you want to exclude event reporting, configure this on the **Issue Exclusions** page (**Settings** → **Exception Configurations** → **Issue Exclusions**).

Keep in mind the following:

* Prior to Cortex XSIAM version 1.3, legacy exceptions were configured through profiles.
* Starting with version 1.3, Cortex XSIAM enables you to manage the malware security exceptions from a central location and easily apply them across multiple profiles in the **Legacy Agent Exceptions Management** page.
* On Linux, an exception applies to agents installed with the Standard and Cloud Optimized agent types. You don't need to create a separate exception for each agent type.

To manage the prevention profile exceptions from **Exception Configuration**, you must first migrate your existing exceptions configured via the prevention profiles.

Your migrated rules are displayed on the **Settings** → **Exception Configurations** → **Legacy Agent Exceptions** page. For more information about the migration, see [Exception configuration](exception-configuration.md).

1. Select **Settings** → **Exception Configurations** → **Legacy Agent Exceptions**, and then click **+ Add Rule**.
2. Select the platform for which you want to create an agent exception.
3. Select the module for which you want to create an exception. Optionally, select **Select all** to apply the exception to all profiles for this module or select specific profiles.
4. For each module, enter the file or folder path that you want to add to the exception rule, and press ENTER. Repeat this step to add additional paths to the rule.
5. Select the endpoint profiles to which you want to apply this rule.
6. Click **Next**.
7. Review the rule, and then select the warning message checkbox.
8. Click **Create**.

> **Note:** ### Important
>
> **Note:** If you don't migrate the legacy exceptions, you can continue to create exceptions through the profiles.
>
> **Note:** * [Add a new exceptions security profile](add-a-legacy-exception-rule-for-endpoints/add-a-new-exceptions-security-profile.md)
> * [Add a global endpoint policy exception](add-a-legacy-exception-rule-for-endpoints/add-a-global-endpoint-policy-exception.md)
> **Note:** * [Set up exploit prevention profiles](../set-up-exploit-prevention-profiles.md)
> * [Set up malware prevention profiles](../set-up-malware-prevention-profiles.md)
> **Note:** * [Set up restrictions prevention profiles](../set-up-restrictions-prevention-profiles.md)
