# Sensitive data exposure risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI pipeline output data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001401
FType: Sensitive data exposure risk due to unmonitored and publicly exposed Storage Bucket containing GCP Vertex AI pipeline output data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-exposure-risk-due-to-unmonitored-and-publicly-exposed-storage-bucket-containing

## Description

Publicly exposed GCP storage buckets storing Vertex AI pipeline output data pose a significant risk of sensitive data exposure. Unauthorized access could lead to data breaches and compromise sensitive information. Attackers could exploit misconfigured access controls to gain unauthorized access to the bucket and download sensitive data. This exposes the organization to potential regulatory fines, reputational damage, and loss of customer trust. Data breaches may also compromise intellectual property and business strategies. Mitigate this risk by implementing strong access controls and enabling detailed logging. Restrict access to only authorized users and services using granular IAM roles. 'Storage Object Viewer' and 'Storage Object Creator' roles should be cautiously applied. Enabling storage and usage logs allows for monitoring access patterns and aids in identifying and responding to potential threats. Immediately review storage bucket permissions and ensure only necessary users and services have access. Enable both storage and usage logging for all buckets containing sensitive data. Regularly audit access logs and promptly investigate any suspicious activity.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Follow the steps mentioned in the below link to enable Access and Storage logs: Reference : https://cloud.google.com/storage/docs/access-logs
