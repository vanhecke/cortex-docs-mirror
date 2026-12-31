# AI model theft risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI training pipeline output model
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001402
FType: AI model theft risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI training pipeline output model
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-theft-risk-due-to-unmonitored-and-publicly-google-cloud-storage-bucket-5da90e83

## Description

Publicly exposed Google Cloud Storage (GCS) buckets storing Vertex AI training pipeline output models pose a significant risk of AI model theft. Attackers could exploit this attack path by directly accessing the bucket and downloading the model, leading to intellectual property loss and potential misuse. Compromise occurs when a GCS bucket containing a Vertex AI model lacks appropriate access controls and logging. Without logging, unauthorized access goes undetected, hindering investigation and remediation efforts. The stolen model could be used for malicious purposes or provide competitors with a significant advantage. Mitigate this risk by implementing strong access controls, restricting bucket permissions to only authorized users and services. Enable both usage and storage logging on the bucket; this provides detailed audit trails of all access attempts, facilitating detection and response to unauthorized access. Immediately review and restrict access permissions on all GCS buckets containing Vertex AI models. Enable usage and storage logging to monitor access and detect potential breaches. Regularly audit access controls and logs to maintain a secure environment.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Follow the steps mentioned in the below link to enable Access and Storage logs: Reference : https://cloud.google.com/storage/docs/access-logs
