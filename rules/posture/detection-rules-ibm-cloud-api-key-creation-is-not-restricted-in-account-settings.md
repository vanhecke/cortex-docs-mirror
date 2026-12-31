# IBM Cloud API key creation is not restricted in account settings
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_ACCOUNT
Clouds: IBM_CLOUD
FID: 60000761
FType: IBM Cloud API key creation is not restricted in account settings
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-api-key-creation-is-not-restricted-in-account-settings

## Description

Account settings that do not restrict platform API key creation allow any user in the account to mint long-lived credentials, each one a standing authentication path that bypasses interactive sign-in controls. Platform API keys authenticate non-interactively and inherit the permissions of the identity that created them. When creation is unrestricted, every user can generate keys without review, so the number of live credentials grows beyond what any inventory tracks. These keys are not subject to multi-factor prompts or session expiry, and they are commonly embedded in scripts, pipelines and configuration files where they leak into source control or log output. An attacker who compromises a single user session can create a key that survives password resets and session revocation, establishing persistence that outlasts the original intrusion. Unrestricted creation undermines credential governance: the organisation cannot enumerate its authentication surface, cannot age out unused keys with confidence, and cannot contain an incident by invalidating sessions alone. Each unmanaged key is an independent path to the permissions of its owner. Set the account to restrict platform API key creation so only explicitly authorised identities may create keys. Inventory existing keys, revoke those not tied to a current workload, enforce rotation, and monitor for creation events outside approved processes.

## Remediation

Manual steps: IBM IAM Account - Manual remediation steps: Follow the below mentioned URL to enable the API key creation setting: https://cloud.ibm.com/docs/account?topic=account-allow-api-create&interface=ui#allow-all-api-create
