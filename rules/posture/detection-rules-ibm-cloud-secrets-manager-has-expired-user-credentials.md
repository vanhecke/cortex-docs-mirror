# IBM Cloud Secrets Manager has expired user credentials
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000785
FType: IBM Cloud Secrets Manager has expired user credentials
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-has-expired-user-credentials

## Description

IBM Cloud Secrets Manager stores credentials as typed secrets, and a username_password secret holds a user credential pair for an application or service account. A secret may carry an expiration date, after which the credential is considered no longer valid and should be replaced or removed. This policy identifies user credential secrets that have expired, and also those that carry no expiration date at all. A secret qualifies when its expiration date has passed or is immediately imminent, or when no expiration date was ever set. An expired credential left in the store is usually still accepted by the system that issued it, because expiry in the secret store does not revoke the account password. What remains is a working login that has dropped out of active management, which is precisely the kind of account that escapes periodic access review and retains permissions long after the need for them ended. A credential with no expiry presents the same risk without a deadline, since nothing ever forces a reconsideration of whether it should still exist. As a remediation, review each reported secret, confirm whether the account is still required, and disable or delete it in the identity system if it is not. For credentials that remain in use, rotate the password, set an expiration date matching the organisation's credential lifetime policy, and schedule replacement ahead of that date.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: If the IBM Cloud Secrets Manager user credentials secret is expired, secret needs to be deleted. Please use below URL as reference: https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-delete-secrets&interface=ui#delete-secret-ui If the IBM Cloud Secrets Manager user credentials is about to be expired, secret has to be rotated. Please use below URL as reference: https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manual-rotation&interface=ui#manual-rotate-user-credentials-ui Please make sure to set an expiration date for each secret. Please follow the below steps to set an expiration date: Log in to the IBM Cloud Console Click on Menu Icon and navigate to 'Resource list', from the list of resources select secret manager instance in which reported secret resides, under security section. Select the secret. Under 'Expiration date' section, provide expiration date as required. Click on 'Update'.
