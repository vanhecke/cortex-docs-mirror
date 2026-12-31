# IBM Cloud Secrets Manager arbitrary secrets have aged more than 90 days without being rotated
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000781
FType: IBM Cloud Secrets Manager arbitrary secrets have aged more than 90 days without being rotated
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-arbitrary-secrets-have-aged-more-than-90-days-without-being-rotated

## Description

IBM Cloud Secrets Manager stores credentials, keys and other sensitive values as secrets of several types. An arbitrary secret holds an opaque value supplied by the user, typically an API key, token or connection string that the service cannot interpret or rotate on the owner's behalf. The last update timestamp records when the stored value was most recently changed. This policy identifies active arbitrary secrets whose value has not been updated for more than 90 days. The check reads the secret type, its state and the last update timestamp, and reports the secrets whose age exceeds the threshold. A credential that is never rotated accumulates exposure for as long as it remains valid. Every system it was copied into, every log that captured it and every person who held it during that period retains the ability to authenticate, including people whose access should have ended when they changed roles or left. Because an arbitrary secret is opaque to the service, no automatic rotation protects it, so the stale value stays usable indefinitely and a leak that happened months ago remains exploitable today. As a remediation, generate a replacement value in the upstream system, store it as a new version of the secret, and update the consuming applications to read the new version. Establish a recurring rotation schedule of 90 days or less and verify that each rotation is reflected in the secret's update timestamp.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: Log in to the IBM Cloud Console Click on Menu Icon and navigate to 'Resource list'. From the list of resources, select the secret manager instance in which the reported secret resides, under security section. Select the secret and click on 'Actions' dropdown. Select 'Rotate' from the dropdown. In the 'Rotate secret' screen, provide data as required. Click on 'Rotate'.
