# AI model theft risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI model
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001403
FType: AI model theft risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI model
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-theft-risk-due-to-unmonitored-and-publicly-google-cloud-storage-bucket-e8f04e14

## Description

Unauthorized access to sensitive Vertex AI models stored in publicly exposed Google Cloud Storage (GCS) buckets poses a significant data breach risk. Attackers could exploit this attack path by directly accessing the bucket and downloading the models. This compromises the confidentiality and intellectual property of the AI models, potentially leading to financial loss and reputational damage. The attack involves attackers discovering publicly accessible GCS buckets containing Vertex AI models. Lack of logging prevents detection of unauthorized access attempts, hindering incident response and investigation. Successful exploitation leads to model theft, enabling malicious use or replication. This also violates data privacy regulations if the models contain sensitive information. Mitigate this risk by enforcing least privilege access and enabling both usage and storage logging for all GCS buckets storing Vertex AI models. Usage logs record all bucket requests, enabling timely detection of unauthorized access. Storage logs monitor storage consumption, helping identify unusual activity. Combining these logs facilitates comprehensive monitoring and rapid incident response. Immediately enable usage and storage logging on all GCS buckets containing Vertex AI models. Regularly review access control lists (ACLs) to ensure only authorized entities can access these buckets. Proactive monitoring of these logs is crucial to identify and respond swiftly to any suspicious activity.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Follow the steps mentioned in the below link to enable Access and Storage logs: Reference : https://cloud.google.com/storage/docs/access-logs
