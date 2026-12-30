# GCP Secrets Manager secret has no expiration date

ID: posture/detection-rules-gcp-secrets-manager-secret-has-no-expiration-date
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Secret Manager secrets lacking expiration dates pose a significant security risk, allowing compromised credentials to remain active indefinitely. The GCP Secret Manager service allows storing sensitive data like API keys and passwords. A missing expiration date on a secret means that even if the secret is compromised, it remains valid for an unlimited time, increasing the window of opportunity for attackers to exploit the compromised credentials and potentially gain unauthorized access to systems or data. This significantly expands the potential impact of a breach. Such misconfiguration could lead to data breaches, unauthorized access, and significant financial and reputational damage. Implementing expiration dates limits the impact of a compromise, as compromised credentials will eventually expire, rendering them useless to attackers. This is a crucial security best practice to minimize the risk and limit the duration of a potential breach. To mitigate this risk, ensure all secrets in GCP Secret Manager have defined expiration dates. Regularly review and update these dates to reflect the appropriate lifecycle of the secret. Consider automating the renewal process using appropriate tools and scripting to ensure secrets remain secure and have controlled lifespans.

## Response

Manual steps: Google Secrets Manager - Manual remediation steps: Sign in to the Google Cloud Management Console. Navigate to the 'Secrets Manager' page Under 'Secrets', click on the reported secret Select 'EDIT SECRET' on the top navigation bar Under the 'Edit secret' page, under 'Expiration', select the 'Set expiration date' checkbox and set the date and time for expiration Click on 'UPDATE SECRET'.
