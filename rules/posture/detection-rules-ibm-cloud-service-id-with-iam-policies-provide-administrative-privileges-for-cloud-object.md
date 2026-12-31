# IBM Cloud Service ID with IAM policies provide administrative privileges for Cloud object storage buckets
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000889
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for Cloud object storage buckets
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-cloud-object

## Description

Service IDs holding the 'Administrator' role for Cloud Object Storage can read, overwrite, and delete every object in the buckets the policy covers, along with the bucket configuration itself. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' on Cloud Object Storage without narrowing the scope to a resource group, bucket, or service instance gives the holder unrestricted reach over stored data. Service ID credentials are long-lived and often embedded in pipelines, container images, and application configuration, so a single leaked key exposes the full contents of those buckets and the ability to change who else can reach them. Object storage commonly holds backups, exported logs, customer records, and build artefacts. An attacker with administrative rights can exfiltrate that data, encrypt or delete it to force an outage, relax bucket policies until the contents are publicly reachable, or quietly replace artefacts that downstream systems trust. Grant service IDs only the roles their workload needs, using a reader or writer role in place of 'Administrator' wherever possible, and scope each policy to a single bucket or resource group. Review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload. Prefer short-lived credentials where the platform supports them.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', and click on 'Service IDs' in the left panel. Select the Service ID that is reported and that you want to edit access to. Under the 'Access' tab, go to the 'Access policies' section and click on the three dots on the right corner of a row for the policy that has administrator permission on the 'IBM Cloud Object Storage' service. Click on Remove or Edit to assign limited permission to the policy. Review the policy details that you're about to edit or remove, and confirm by clicking Save or Remove.
