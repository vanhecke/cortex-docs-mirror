---
description: >-
  Review the IBM Cloud Base (including Discovery Engine) permissions that Cortex
  XSIAM requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# Base (including Discovery Engine) permissions

Base and Discovery Engine permissions are the mandatory access policies required to onboard your IBM Cloud account to Cortex XSIAM. They provide read-only inventory of IBM Cloud resources and account configuration.

{% hint style="warning" %}
**Important:** The Base and Discovery Engine capabilities are mandatory. Cortex XSIAM deploys them automatically when you onboard an IBM Cloud account. This onboarding includes no other capabilities.
{% endhint %}

The following table lists the identity, access policies, and custom roles for Base (including Discovery Engine):

| Identity, access policy, or role                                                                                                         | Description                                                                                                  | Created when             |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------ |
| [Cortex XSIAM service ID (cortex-{suffix}-service-id)](base-including-discovery-engine/cortex-xsiam-service-id-cortex-suffix-service-id) | This IBM Cloud service ID is the identity that Cortex XSIAM authenticates as.                                | Account onboarding only. |
| [Access policies](base-including-discovery-engine/access-policies)                                                                       | The template assigns the following access policies to the service ID.                                        | –                        |
| [CortexKmsRole{SUFFIX} (Key Protect)](base-including-discovery-engine/cortexkmsrole-suffix-key-protect)                                  | This custom role lets Cortex XSIAM read key management policies and governance configuration in Key Protect. | –                        |
| [CortexSmRole{SUFFIX} (Secrets Manager)](base-including-discovery-engine/cortexsmrole-suffix-secrets-manager)                            | This custom role lets Cortex XSIAM list secrets and read secret policies in Secrets Manager.                 | –                        |
| [CortexIamRole{SUFFIX} (IAM Identity)](base-including-discovery-engine/cortexiamrole-suffix-iam-identity)                                | This custom role lets Cortex XSIAM read account activity reports, MFA settings, and service ID details.      | –                        |
| [CortexCosRole{SUFFIX} (Cloud Object Storage)](base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage)                | This custom role lets Cortex XSIAM read the security configuration of Cloud Object Storage buckets.          | –                        |

## Custom roles

The template creates the following custom roles where no built-in IBM Cloud role grants only the read access that Cortex XSIAM needs. Each custom role contains only read actions. The action set of each role is distinct, so the roles can be created in accounts that already contain read-only roles from other vendors.

In the role names, `{SUFFIX}` is the cloud instance suffix in uppercase, without hyphens or other non-alphanumeric characters.
