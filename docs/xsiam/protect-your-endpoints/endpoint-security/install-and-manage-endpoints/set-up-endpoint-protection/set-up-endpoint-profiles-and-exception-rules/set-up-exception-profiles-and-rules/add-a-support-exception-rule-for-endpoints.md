# Add a support exception rule for endpoints

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up exception profiles and rules > Add a support exception rule for endpoints
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/add-a-support-exception-rule-for-endpoints
Products: cortex-xsiam
Summary: Add Cortex XSIAM support exception rules for endpoint troubleshooting and compatibility.
You can define and manage exceptions based on files received from the customer support team. You can apply the rule across all of your endpoints or to specific profiles.

Keep in mind the following:

* Prior to Cortex XSIAM version 1.3, support exceptions were configured through profiles.
* Starting with version 1.3, Cortex XSIAM enables you to manage the support exceptions from a central location and easily apply them across multiple profiles on the **Support Exception Rules** page.

To manage the prevention profile exceptions from **Exception Configuration**, you must first migrate your existing exceptions configured via the Prevention profiles.

Your migrated rules are displayed on the **Settings** → **Exception Configurations** → **Support Exception Rules** page. For more information about the migration, see [Exception configuration](exception-configuration.md).

1. From **Settings** → **Exception Configuration** → **Support Exception Rules**, click **+ Import from file**.
2. Locate the JSON file you received from the customer support team.
3. Select to apply the rule to specific **Profiles** or select **Global** to apply to all endpoints.

> **Note:** ### Important
>
> **Note:** If you don't migrate the legacy exceptions, you can continue to create exceptions through the profiles.
>
> **Note:** * [Add a new exceptions security profile](add-a-legacy-exception-rule-for-endpoints/add-a-new-exceptions-security-profile.md)
> * [Add a global endpoint policy exception](add-a-legacy-exception-rule-for-endpoints/add-a-global-endpoint-policy-exception.md)
> **Note:** * [Set up exploit prevention profiles](../set-up-exploit-prevention-profiles.md)
> * [Set up malware prevention profiles](../set-up-malware-prevention-profiles.md)
> **Note:** * [Set up restrictions prevention profiles](../set-up-restrictions-prevention-profiles.md)
