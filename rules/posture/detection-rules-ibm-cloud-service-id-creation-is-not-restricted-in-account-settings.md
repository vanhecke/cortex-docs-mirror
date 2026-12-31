# IBM Cloud Service ID creation is not restricted in account settings
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_ACCOUNT
Clouds: IBM_CLOUD
FID: 60000762
FType: IBM Cloud Service ID creation is not restricted in account settings
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-creation-is-not-restricted-in-account-settings

## Description

Account settings that do not restrict service ID creation allow any user to create non-human identities, each able to hold its own access policies and API keys outside the review applied to user accounts. Service IDs exist to authenticate applications rather than people, and they are not bound to a person's joiner-mover-leaver process. When creation is unrestricted, users can create identities, attach access policies and issue keys without oversight, producing principals that no owner is accountable for. An attacker who compromises any user can create a service ID, grant it permissions and retain access through it after the original account is disabled, because remediation that focuses on the human identity leaves the service ID untouched. Unrestricted creation defeats identity governance: the population of privileged principals cannot be enumerated reliably, orphaned identities accumulate as projects end, and containment during an incident is incomplete. Service IDs also authenticate without multi-factor prompts, so each one is a single-factor path into the account. Set the account to restrict service ID creation to explicitly authorised identities. Inventory existing service IDs, assign a named owner to each, remove those with no current workload, review their attached policies against least privilege, and monitor creation events. Their keys are long-lived and survive changes to the human accounts that created them, so include service IDs in access recertification.

## Remediation

Manual steps: IBM IAM Account - Manual remediation steps: Follow the below mentioned URL to enable the restriction to create service IDs: https://cloud.ibm.com/docs/account?topic=account-restrict-service-id-create&interface=ui#enable-restrict-create-serviceid-ui
