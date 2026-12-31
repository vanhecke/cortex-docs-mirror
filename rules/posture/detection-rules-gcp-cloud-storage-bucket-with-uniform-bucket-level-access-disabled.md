# GCP cloud storage bucket with uniform bucket-level access disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000436
FType: GCP cloud storage bucket with uniform bucket-level access disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-storage-bucket-with-uniform-bucket-level-access-disabled

## Description

GCP storage buckets lacking uniform bucket-level access are susceptible to unauthorized data exposure. Cloud Storage buckets without uniform bucket-level access enabled have inconsistent access control settings. Objects within such buckets might inherit permissions individually, potentially leading to unintended public accessibility even if the bucket itself is not publicly accessible. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive data stored in the bucket. The impact of this misconfiguration is data breaches and potential regulatory non-compliance. Enabling uniform bucket-level access ensures that access controls are applied uniformly to all objects within a bucket, simplifying management and reducing the risk of accidental data exposure. This best practice enhances the security posture and maintains data confidentiality. To mitigate this, explicitly enable uniform bucket-level access on all Cloud Storage buckets. Regularly audit bucket configurations to identify and remediate any instances where this setting is disabled. Implement strong access controls and least privilege principles to further enhance security.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: log in to GCP Console Navigate to 'Storage' Click on 'Browser' to get the list of storage buckets Search for the alerted bucket and click on the bucket name From the top menu go to 'PERMISSION' tab Under the section 'Access control' click on 'SWITCH TO UNIFORM' On the pop-up window select 'uniform' Click on 'Save'
