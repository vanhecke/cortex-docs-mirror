# OCI Kubernetes Engine Cluster pod security policy not enforced misconfiguration detected in code
RuleID: APPSEC2_OCI_6
Sev: LOW
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-oci-6

## Impact

This rule is checking to ensure that the pod security policy is enforced for Kubernetes Engine Clusters. A pod security policy is a cluster-level resource that controls the security-sensitive aspects of the pod specification. This rule checks if this safety protocol is in place. If this policy is not enforced, it may leave the Kubernetes Engine Clusters vulnerable to security issues. The absence of this policy may allow the creation and modification of pods that may affect the stability and integrity of the overall cluster. Therefore, not having a Kubernetes Engine Cluster pod security policy enforced is recognized as a bad practice due to its potential risks to security and stability.

## How to Fix

Resource: oci_containerengine_cluster Arguments: options.admission_controller_options.is_pod_security_policy_enabled This Cortex Cloud AppSec rule indicates that the Kubernetes Engine Cluster pod security policy is not enforced. To fix this issue, you need to enable PodSecurityPolicy in your Kubernetes Engine. A Kubernetes Pod Security Policy is a cluster-level resource that controls security sensitive aspects of the pod specification. In the secure code above, "is_pods_security_enabled" is set to true, meaning that the Pod Security Policy is being enforced. This will ensure that any pod that violates the policy will not be created. This enhances the security of your cluster by ensuring that only secure pods are allowed to be run. resource "oci_containerengine_cluster" "pass" { options { admission_controller_options { + is_pod_security_policy_enabled = "True" } persistent_volume_config { freeform_tags = { "ClusName" = pud_cluster } } } vcn_id = oci_core_vcn.pud_oci_core_vcn.id }
