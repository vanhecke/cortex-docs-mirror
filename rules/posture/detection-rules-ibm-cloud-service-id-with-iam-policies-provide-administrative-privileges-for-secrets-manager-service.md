# IBM Cloud Service ID with IAM policies provide administrative privileges for Secrets Manager service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000804
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for Secrets Manager service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-secrets-manager-service

## Description

Service IDs holding the 'Administrator' role for the Secrets Manager service can read, rotate, and destroy the secrets that other systems in the account depend on. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' on Secrets Manager without narrowing the scope to a resource group, secret group, or service instance turns one credential into access to all of them. Service ID credentials are long-lived and frequently embedded in pipelines and container images, so a leaked key yields not only the secret store but the certificates, database passwords, and API keys held inside it. Secrets Manager sits at the root of the credential hierarchy, so its compromise cascades. An attacker who reads its contents inherits every identity those secrets represent, and one who deletes or rotates them can break authentication across unrelated services at once, turning a confidentiality breach into an availability incident. Grant service IDs only the roles their workload needs, using a reader role limited to the specific secret group an application consumes in place of 'Administrator', and scope each policy to a single instance or resource group. Review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Service IDs' in the left panel. Select the Service ID which is reported and you want to edit access for. Under the 'Access' tab, go to the 'Access policies' section > Click on three dots on the right corner of a row for the policy, which has administrator permission on 'Secrets Manager' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
