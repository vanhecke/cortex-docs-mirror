# GCP KMS Symmetric key not rotating in every 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_KMS_CRYPTO_KEYS
Clouds: GCP
FID: 60000692
FType: GCP KMS Symmetric key not rotating in every 90 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kms-symmetric-key-not-rotating-in-every-90-days

## Description

GCP Cloud Key Management Service (KMS) symmetric keys not rotating every 90 days present a significant security risk. Failure to rotate these keys regularly allows attackers persistent access to encrypted data if the key is compromised. Symmetric keys protect sensitive data; if a key is not rotated, a breach exposing this key grants attackers long-term access to the associated data. This misconfiguration exposes sensitive data to unauthorized access or modification, potentially leading to data breaches and regulatory non-compliance. The longer a key remains active, the higher the risk of compromise. The impact of this misconfiguration includes data breaches, reputational damage, and potential financial losses. Regular key rotation mitigates the risk of prolonged data exposure following a compromise. Rotating keys frequently ensures that even if an attacker obtains an old key, its lifespan is limited. To remediate this, ensure all GCP KMS symmetric keys have a 'rotation period' set to 90 days or less. Regularly audit key rotation schedules to confirm ongoing compliance.

## Remediation

Manual steps: Google Cloud KMS Crypto Keys - Manual remediation steps: To configure automatic rotation for GCP KMS Symmetric keys, please refer to the URL given below and configure "Rotation period" to less than or equal to 90 days: https://cloud.google.com/kms/docs/rotating-keys#automatic
