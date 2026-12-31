# IBM Cloud Secrets Manager has expired arbitrary secrets
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000784
FType: IBM Cloud Secrets Manager has expired arbitrary secrets
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-has-expired-arbitrary-secrets

## Description

IBM Cloud Secrets Manager stores credentials and other sensitive values as secrets, and an arbitrary secret holds an opaque value such as an API key or token. A secret may carry an expiration date, after which it is considered no longer valid and should be replaced or removed. This policy identifies arbitrary secrets that have expired, and also those that carry no expiration date at all. A secret qualifies when its expiration date has passed or is immediately imminent, or when no expiration date was ever set. An expired secret that remains in place is usually still accepted by whatever system issued it, because expiry in the secret store does not revoke the underlying credential. The result is a value that nobody is tracking yet still grants access, left behind precisely because it fell out of active management. A secret with no expiry is the same problem without a deadline: it never prompts a review, so it stays valid indefinitely and quietly outlives the system or the person it was created for. As a remediation, review each reported secret, confirm whether the underlying credential is still needed, and revoke it in the issuing system if it is not. For secrets that remain in use, set an expiration date consistent with the organisation's credential lifetime policy and schedule replacement before that date arrives.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: If the IBM Cloud Secrets Manager Arbitrary secret is expired, the secret needs to be deleted. Please use below URL as reference: https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-delete-secrets&interface=ui#delete-secret-ui If the IBM Cloud Secrets Manager Arbitrary secret is about to be expired, the secret has to be rotated. Please use below URL as reference: https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manual-rotation&interface=ui#manual-rotate-arbitrary-ui Make sure to set an expiration date for each secret. Please follow the below steps to set an expiration date: Log in to the IBM Cloud Console Click on Menu Icon and navigate to 'Resource list', from the list of resources select secret manager instance in which the reported secret resides, under security section. Select the secret. Under 'Expiration date' section, provide expiration date as required. Click on 'Update'.
