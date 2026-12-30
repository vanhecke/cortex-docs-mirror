# GCP Secrets Manager secret not encrypted with CMEK

ID: posture/detection-rules-gcp-secrets-manager-secret-not-encrypted-with-cmek
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unencrypted secrets in Google Cloud Platform (GCP) Secret Manager pose a significant security risk. Secrets lacking Customer-Managed Encryption Keys (CMEK) are protected only by Google-managed keys, reducing organizational control over sensitive data. GCP Secret Manager allows storing sensitive information like API keys and passwords. The service offers CMEK for enhanced security, enabling organizations to manage encryption keys. Failure to use CMEK leaves secrets vulnerable to unauthorized access if Google's key management is compromised, potentially leading to data breaches and compliance violations. A misconfiguration resulting in unencrypted secrets exposes sensitive data to potential attackers with access to Google's infrastructure. Using CMEK ensures that only entities with access to the customer-managed key can decrypt and access the secrets, significantly reducing the risk of data breaches and enhancing compliance posture. To mitigate this risk, explicitly encrypt all GCP Secret Manager secrets with a CMEK. Regularly audit secrets to ensure compliance and promptly remediate any unencrypted secrets discovered. Implement strong access controls for the CMEK itself, limiting access only to authorized personnel.

## Response

Sign in to the Google Cloud Management Console. Navigate to the 'Secrets Manager' page Under 'Secrets', click on the reported secret Select 'EDIT SECRET' on the top navigation bar Under the 'Edit secret' page, under 'Encryption', select the 'Customer-managed encryption key (CMEK)' radio button and Select a CMEK key for each location Click on 'UPDATE SECRET'.
