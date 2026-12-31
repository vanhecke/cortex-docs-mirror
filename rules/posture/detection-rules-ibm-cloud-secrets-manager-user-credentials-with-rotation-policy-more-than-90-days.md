# IBM Cloud Secrets Manager user credentials with rotation policy more than 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_SECRETS_MANAGER_SECRET
Clouds: IBM_CLOUD
FID: 60000918
FType: IBM Cloud Secrets Manager user credentials with rotation policy more than 90 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-secrets-manager-user-credentials-with-rotation-policy-more-than-90-days

## Description

IBM Cloud Secrets Manager can rotate a username_password secret automatically on a schedule defined by a rotation policy, which specifies whether automatic rotation is enabled together with an interval and the unit that interval is measured in. A policy may be absent, disabled, or configured with an interval longer than the organisation permits. This policy identifies active user credential secrets whose rotation arrangements are weaker than a 90 day cycle. A secret qualifies when automatic rotation is switched off, when the interval is expressed in months and exceeds three, or when it is expressed in days and exceeds ninety. The longer a credential remains unchanged, the more systems, logs and individuals accumulate the ability to use it, and the longer an undetected leak stays exploitable. Rotation is what bounds that window, so a disabled or lengthy policy leaves the credential valid well past the point where its exposure can still be reasoned about. Service account credentials are especially exposed because they are widely distributed across automation and seldom protected by a second factor. As a remediation, enable automatic rotation on the secret and set the interval to ninety days or fewer, expressed in days or in no more than three months. Confirm that the consuming applications read the secret dynamically rather than caching a copy, so that rotation does not interrupt them.

## Remediation

Manual steps: IBM Secrets Manager Secret - Manual remediation steps: To set a rotation policy for user credentials, follow the below steps: Log in to the IBM Cloud Console Click on the menu icon and navigate to 'Resource list'. From the list of resources, select the secret manager instance in which the reported secret resides under the security section. Select the secret. Under the 'Rotation' tab, enable 'Automatic secret rotation'. Set 'Rotation Interval' to less than 90 days. Set 'General password settings' according to the requirements. Click on 'Update'.
