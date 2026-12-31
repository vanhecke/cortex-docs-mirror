# GCP Storage bucket CMEK not rotated every 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_KMS_CRYPTO_KEYS
Clouds: GCP
FID: 60001437
FType: GCP Storage bucket CMEK not rotated every 90 days
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-cmek-not-rotated-every-90-days

## Description

GCP Storage buckets using Customer-Managed Encryption Keys (CMEKs) that aren't rotated at least every 90 days pose a significant security risk. Prolonged use of the same CMEK increases the probability of compromise, potentially leading to unauthorized data access and breaches. Cloud Storage uses CMEKs to encrypt data at rest. However, a static CMEK, if compromised, grants attackers access to all data encrypted with that key. Failure to regularly rotate CMEKs weakens this crucial security layer, leaving sensitive data vulnerable to theft or modification. Untrusted actors gaining access to the key can exploit this misconfiguration. The impact of this misconfiguration is data exposure and potential data breaches. Regular key rotation significantly minimizes the window of opportunity for attackers to exploit a compromised key, enhancing data confidentiality and integrity. It's a fundamental best practice to limit the risk of persistent key vulnerabilities. To mitigate this risk, implement automated CMEK rotation schedules for all GCP Storage buckets using CMEKs. Configure the rotation period to be less than 90 days. Regularly audit and monitor the rotation status of all CMEKs to ensure the schedule is maintained and effective.

## Remediation

Log in to GCP console Navigate Cloud Storage Buckets page Click on the reported bucket Go to 'Configuration' tab Under 'Default encryption key', click on the key name Click on 'EDIT ROTATION PERIOD' Select 90 days or less for 'Rotation period' dropdown Click 'SAVE'
