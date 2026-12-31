# IBM Cloud Secrets Manager user credentials have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000782
FType: IBM Cloud Secrets Manager user credentials have aged more than 90 days without being rotated
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-user-credentials-have-aged-more-than-90-days-without-being-rotated

## Description

IBM Cloud Secrets Manager stores credentials as typed secrets, and a username_password secret holds a user credential pair for an application or service account. The last update timestamp records when the stored value was most recently changed, which for a credential means when the password was last rotated. This policy identifies active user credential secrets that have not been updated for more than 90 days. The check reads the secret type, its state and the last update timestamp, and reports those whose age exceeds the threshold. A password that is never rotated accumulates exposure for as long as it stays valid. Every system it was deployed into, every log or configuration file that captured it and every person who handled it during that period retains the ability to authenticate, including people whose access should have ended when they changed roles. Long-lived service account credentials are particularly attractive because they rarely have multi-factor protection and their use blends into normal automated traffic, so a credential leaked months ago can still be used without appearing anomalous. As a remediation, rotate the password in the identity system, store the new value as a fresh version of the secret, and update the consuming applications. Enable automatic rotation where the secret type supports it, and otherwise establish a recurring schedule of 90 days or less.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: Log in to the IBM Cloud Console Click on Menu Icon and navigate to 'Resource list'. From the list of resources, select the secret manager instance in which the reported secret resides, under security section. Select the secret and click on 'Actions' dropdown. Select 'Rotate' from the dropdown. In the 'Rotate secret' screen, provide data as required. Click on 'Rotate'.
