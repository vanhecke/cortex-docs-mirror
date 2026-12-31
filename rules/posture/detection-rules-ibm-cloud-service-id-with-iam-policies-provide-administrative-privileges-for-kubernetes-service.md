# IBM Cloud Service ID with IAM policies provide administrative privileges for Kubernetes Service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_SERVICE_ID
Clouds: IBM_CLOUD
FID: 60000801
FType: IBM Cloud Service ID with IAM policies provide administrative privileges for Kubernetes Service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-service-id-with-iam-policies-provide-administrative-privileges-for-kubernetes-service

## Description

Service IDs holding the 'Administrator' role for the Kubernetes Service can create, reconfigure, and delete clusters, and can obtain the credentials needed to operate the workloads running inside them. Service IDs authenticate applications and automation rather than people, and an access policy that grants 'Administrator' on the Kubernetes Service without narrowing the scope to a resource group or cluster instance gives the holder control of the container platform itself. Service ID credentials are long-lived and frequently embedded in build pipelines and container images, so a leaked key lets an adversary retrieve cluster configuration, schedule their own workloads, and reach every secret those workloads mount. A compromised cluster is a foothold rather than a single resource. An attacker can deploy persistent containers, harvest the service account tokens inside the cluster to pivot into other cloud services, weaken admission controls, or delete node pools and cause an outage across every application the cluster hosts. Grant service IDs only the roles their workload needs, using a read-only or namespace-scoped role in place of 'Administrator' wherever possible, and scope each policy to a single cluster or resource group. Review service ID policies on a fixed cadence, rotate API keys, and remove identities that no longer serve an active workload.

## Remediation

Manual steps: IBM IAM Service ID, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', and click on 'Service IDs' in the left panel. Select the Service ID which is reported and you want to edit access for. Under the 'Access' tab, go to the 'Access policies' section, and click on the three dots on the right corner of a row for the policy which is having Administrator permission on 'Kubernetes Service'. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
