# GCP backend bucket having dangling GCP Storage bucket
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_BACKEND_BUCKET
Clouds: GCP
FID: 60000828
FType: GCP backend bucket having dangling GCP Storage bucket
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-backend-bucket-having-dangling-gcp-storage-bucket

## Description

Dangling GCP Storage buckets linked to GCP backend buckets pose a significant security risk, enabling attackers to potentially take over the bucket and serve malicious content. GCP backend buckets, often used by load balancers for static content delivery, may be configured to point to a GCP Storage bucket. If this linked storage bucket is deleted or doesn't exist within the same project, a misconfiguration arises. An attacker could create a bucket with the same name in their project, intercepting traffic intended for the original bucket. This allows them to host malicious content, facilitating phishing or malware distribution. The impact of this misconfiguration is the potential for a complete compromise of the service associated with the backend bucket. Maintaining a valid link between the backend bucket and the storage bucket is crucial to prevent unauthorized access and maintain service integrity. Preventing attacker-controlled bucket takeover protects data and users. To mitigate this risk, regularly verify the existence of storage buckets linked to backend buckets. Delete dangling backend bucket configurations. Ensure proper access controls are in place for all storage buckets, limiting access to only authorized users and services. Regular audits of bucket configurations are vital.

## Remediation

Manual steps: Google Cloud Backend Bucket - Manual remediation steps: To mitigate the risk, either delete the GCP backend bucket or create a GCP Storage bucket with the name in your account to which the GCP backend bucket points. Delete GCP backend bucket To delete a GCP backend bucket, it should be disassociated from all GCL Load balancers first. The following steps might be followed: Identify the backend bucket pointing to a non-existing GCP Storage bucket. Login to GCP Portal Go to Network services -> Load Balancing Click on "Backends" Note the names of load balancers that are using the GCP backend bucket. Names are shown under the "Load balancer" column Click on the "LOAD BALANCERS" tab Click on the load balancer name for each load balancer identified in step 4 and repeat the following steps: After opening the load balancer page, click on "EDIT" Go to Backend configuration Under the "Backend buckets" section, remove the GCP backend bucket by clicking "cross" icon in front of it Go to Routing rules. Edit the rules as desired. Remove any rules pointing to the reported backend bucket. Click Update Click and switch back to the "Backends" tab Select the GCP backend bucket, the option to delete now should be available. Click "Delete" -> "DELETE" Create a new GCP Storage bucket Refer to the following link on how to create a new GCP Storage bucket and create a new bucket with the same name as the one the GCP backend bucket is pointing to: https://cloud.google.com/storage/docs/creating-buckets#create_a_new_bucket
