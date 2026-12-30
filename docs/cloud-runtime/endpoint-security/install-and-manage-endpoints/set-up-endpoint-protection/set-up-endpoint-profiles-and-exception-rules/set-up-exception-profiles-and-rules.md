# Set up exception profiles and rules

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Set up endpoint protection > Set up endpoint profiles and exception rules > Set up exception profiles and rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-exception-profiles-and-rules
Products: cortex-cloud-runtime, cortex-cloud
Exception profiles override the security policy in scenarios such as:

* Allow a process or a file to run on an endpoint
* Allow a known digital signer
* Allow access to specific URLs (via Safari) or telephone numbers
* Disable a specific behavioral threat protection (BTP) rule
* Import exceptions from the Cortex Cloud support team

**Add a legacy exception rule for endpoints**

Legacy Exception rules enable you to configure an exception to prevention and protection modules on endpoints for selected profiles.

Items included in allow lists may continue to generate Cortex Cloud security events. If you want to exclude event reporting, configure this on the **Issue Exclusions** page (**Settings** → **Exception Configurations** → **Issue Exclusions**).

Keep in mind the following:

* Prior to Cortex Cloud version 3.5, legacy exceptions were configured through profiles.
* Starting with version 3.5, Cortex Cloud enables you to manage the malware security exceptions from a central location and easily apply them across multiple profiles in the **Legacy Agent Exceptions Management** page.

To manage the prevention profile exceptions from **Exception Configuration**, you must first migrate your existing exceptions configured via the prevention profiles.

Your migrated rules are displayed on the **Settings** → **Exception Configurations** → **Legacy Agent Exceptions** page. For more information about the migration, see [Exception configuration](set-up-exception-profiles-and-rules/exception-configuration.md).

1. Select **Settings** → **Exception Configurations** → **Legacy Agent Exceptions**, and then click **+ Add Rule**.
2. Select the platform for which you want to create an agent exception.
3.  Select the module for which you want to create an exception. Optionally, select **Select all** to apply the exception to all profiles for this module or select specific profiles.


## Parts

- [Part 2](set-up-exception-profiles-and-rules--02-part-2.md)
- [Part 3](set-up-exception-profiles-and-rules--03-part-3.md)
- [Part 4](set-up-exception-profiles-and-rules--04-part-4.md)
