# GCP User managed service account keys are not rotated for 90 days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT_KEY
Clouds: GCP
FID: 60000153
FType: GCP User managed service account keys are not rotated for 90 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-user-managed-service-account-keys-are-not-rotated-for-90-days

## Description

Google Cloud Platform (GCP) user-managed service account keys older than 90 days pose a significant security risk. These keys, if compromised, allow unauthorized access to resources even after an employee leaves or credentials are stolen. User-managed service accounts provide access to GCP resources. Failure to rotate keys regularly leaves a large attack window. A compromised or leaked key, even an old one, could be used for malicious activities such as data exfiltration, unauthorized resource modification, or even complete account takeover. The impact of unrotated keys can be severe, resulting in data breaches, service disruptions, and regulatory non-compliance. Regular key rotation significantly reduces the likelihood of successful attacks by limiting the timeframe a compromised key remains active. This best practice ensures that even if a key is compromised, its validity is short-lived. To mitigate this risk, implement automated key rotation for all user-managed service accounts. Configure a schedule that rotates keys at least every 90 days. Use the GCP console or command-line tools to enforce this rotation policy. Regular audits should verify the policy's effectiveness and identify any accounts lacking proper rotation.

## Remediation

Manual steps: Google Cloud IAM Service Account Key - Manual remediation steps: To fix this alert, delete the old key which is older than 90 or more days, and Create a new key for that particular service account. To delete user-managed Service Account Key older than 90 days: Login to GCP Portal Go to APIs & Services (Left Panel) Select 'Credentials' and Under section 'Service Accounts', select the service account for which we need to delete the key On the page 'Service account details' select the tab 'KEYS' Click on the delete icon for the listed key after confirming the creation date is older than 90 To Create a new user-managed Service Account Key for a Service Account: Login to GCP Portal Go to APIs & Services (Left Panel) Select 'Credentials' and Under the section 'Service Accounts', select the service account for which we need a key On the page 'Service account details' select the tab 'KEYS' Under 'ADD KEY' dropdown, select 'Create new key' Select desired key type format among JSON or P12 Click on CREATE button, It will download the private key. Keep it safe. Click on CLOSE if promptedIt will redirect to the APIs & Services Credentials page. Make a note of the New ID displayed in the section Service account keys with the new creation date. NOTE: Rotating the service account key might break communication for depending applications. Dependent applications need to configure manually with a new key id.
