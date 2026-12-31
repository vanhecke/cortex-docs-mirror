# IBM Cloud user with IAM policies provide administrative privileges for Kubernetes Service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000794
FType: IBM Cloud user with IAM policies provide administrative privileges for Kubernetes Service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-kubernetes-service

## Description

Users holding the 'Administrator' role for the Kubernetes Service can create, reconfigure, and delete clusters, and can obtain the credentials needed to operate the workloads running inside them. An access policy that grants a user 'Administrator' on the Kubernetes Service without narrowing the scope to a resource group or cluster instance gives that person control of the container platform itself. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so an attacker who takes over the account can retrieve cluster configuration, schedule their own workloads, and reach every secret those workloads mount. A compromised cluster is a foothold rather than a single resource. An attacker can deploy persistent containers, harvest the service account tokens inside the cluster to pivot into other cloud services, weaken admission controls, or delete node pools and cause an outage across every application the cluster hosts. Assign users the least privileged role that supports their work, using a read-only or namespace-scoped role in place of 'Administrator' wherever possible, and scope each policy to a single cluster or resource group. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section, click on three dots on the right corner of a row for the policy which is having Administrator permission on 'Kubernetes Service'. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove
