# OCI Kubernetes Engine Cluster pod security policy not enforced
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_CONTAINERS_ARTIFACTS_KUBERNETES_CLUSTER
Clouds: OCI
FID: 60000711
FType: OCI Kubernetes Engine Cluster pod security policy not enforced
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-kubernetes-engine-cluster-pod-security-policy-not-enforced

## Description

Unenforced pod security policies on OCI Kubernetes Engine clusters allow containers to run with excessive privileges, increasing the risk of unauthorized access and data breaches. OCI Kubernetes Engine clusters rely on Pod Security Policies (PSPs) to restrict container capabilities. Without enforced PSPs, attackers could deploy malicious pods with elevated privileges, potentially leading to data exfiltration, lateral movement, and complete cluster compromise. The absence of enforced PSPs leaves containers vulnerable to exploits. Attackers could leverage these vulnerabilities to gain root access within the cluster, allowing them to execute arbitrary code, access sensitive data, or disrupt cluster operations. This misconfiguration significantly increases the attack surface and undermines the security posture of the entire Kubernetes environment. A successful attack could result in data loss, service disruption, and reputational damage. Enforcing robust pod security policies is crucial for limiting the blast radius of compromised containers and maintaining the integrity of the cluster. Properly configured PSPs ensure that only authorized containers with necessary permissions can run, mitigating the risk of malicious activity. To remediate this, implement and enforce stringent pod security policies on all OCI Kubernetes Engine clusters. Regularly review and update these policies to reflect evolving threat landscapes and security best practices. Utilize built-in OCI tools and functionalities to monitor compliance with defined security policies. Prioritize least privilege principles when configuring container permissions.

## Remediation

To configure Pod Security Policies for Container Engine for Kubernetes, refer below URL: https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengusingpspswithoke.htm NOTE: You must define pod security policies for the pod security policy admission controller to enforce when accepting pods into the cluster. If you do not define pod security polices, the pod security policy admission controller will prevent any pods being created in the cluster.
