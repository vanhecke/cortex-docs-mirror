# Exception configuration
> Configure endpoint exception settings and policy behavior in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/exception-configuration, cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/exception-configuration, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules/exception-configuration

To allow full granularity, Cortex enables you to create exceptions from your baseline policy. With these exceptions, you can remove specific folders or paths from evaluation, or disable specific security modules. You can configure exception rules for Cortex protection and prevention actions in a centralized location, and apply them across multiple profiles. The exceptions can be configured from **Settings** → **Exception Configuration**.

* Issue Exclusion rules specify match criteria for issues that you want to suppress.
* IOC/BIOC Suppression rules exclude one or more indicators from an IOC or BIOC rule that takes action on specific behaviors.
* Disable Injection and Prevention rules specify exceptions that bypasses a process from prevention modules and injections.
* Disable Prevention rules specify granular exceptions to prevention actions triggered for your endpoints.
* Legacy Agent Exceptions define prevention profile exception rules for all endpoints.
* Support Exception rules generate exceptions based on files provided by the support team.

[only XSIAM]

Cortex XSIAM enables you to manage the Legacy Agent Exceptions and Support Exception configurations from a central location and easily apply them across multiple profiles in the Agent Exceptions Management page.

[/only]

[only XDR CLOUD-RT]

Prior to Cortex version 3.5, Legacy Agent Exceptions and Support Exceptions were configured through their relevant profiles.

Starting with version 3.5, Cortex enables you to manage the Legacy Agent Exceptions and Support Exception configurations from a central location and easily apply them across multiple profiles in the Agent Exceptions Management page.

[/only]

To manage the Prevention profile exceptions from **Exception Configuration**, you must first migrate your existing exceptions configured via profiles. Your existing exception profiles are migrated per module.

Cortex simulates the migration to enable you to review the results before activating the migration.

### How to migrate existing exceptions

1. Select **Settings** → **Exception Configuration** → **Legacy Exceptions** and click **Start Simulation**.
2. Review the **Legacy Agent Exceptions** and the **Support Exception Rules**.
3. You can then **Activate** the new agent management page or **Cancel** to continue using the Prevention Profiles to configure individual exceptions.

[only XSIAM]

**Warning:**
If you don't migrate the legacy exceptions, you can continue to create exceptions through the profiles.

[/only]

[only XDR CLOUD-RT]

**Note:**
### Important

If you don't migrate the legacy exceptions, you can continue to create exceptions through the profiles.

[/only]

[only XSIAM XDR]

* Add a new exceptions security profile
* Add a global endpoint policy exception
* Set up exploit prevention profiles
* Set up malware prevention profiles
* Set up restrictions prevention profiles

After the migration, you can Add a support exception rule or Add a legacy exception rule.

[/only]

[only CLOUD-RT]

* [Add a new exceptions security profile](add-a-legacy-exception-rule-for-endpoints/add-a-new-exceptions-security-profile.md)
* [Add a global endpoint policy exception](add-a-legacy-exception-rule-for-endpoints/add-a-global-endpoint-policy-exception.md)
* [Set up exploit prevention profiles](../set-up-exploit-prevention-profiles.md)
* [Set up malware prevention profiles](../../../../../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-malware-prevention-profiles.md)
* [Set up restrictions prevention profiles](../set-up-restrictions-prevention-profiles.md)

After the migration, you can [Add a support exception rule](add-a-support-exception-rule-for-endpoints.md) or [Add a legacy exception rule](add-a-legacy-exception-rule-for-endpoints.md).

[/only]
