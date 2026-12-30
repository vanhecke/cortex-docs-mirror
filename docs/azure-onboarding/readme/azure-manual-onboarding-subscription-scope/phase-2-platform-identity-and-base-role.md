# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Subscription Scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
This phase creates the shared resource group and the always-required base role that the Cortex service principal uses to read your subscription.

Note: All Azure resources that support tags must include the following tags:

* `managed_by=paloaltonetworks` (default, always required)
* Any additional tags you configured in the Azure onboarding wizard in Cortex

To add a tag to an Azure resource, use the tag flag in az commands:

```shell
--tags managed_by=paloaltonetworks <your_key>=<your_value>
```


## Parts

- [Part 2](phase-2-platform-identity-and-base-role--02-2-1-create-the-shared-resource-group-required.md)
- [Part 3](phase-2-platform-identity-and-base-role--03-part-3.md)
- [Part 4](phase-2-platform-identity-and-base-role--04-2-3-assign-cortex-platform-base-to-the-cortex-service-princi.md)
