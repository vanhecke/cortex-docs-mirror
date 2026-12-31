# Azure Service Fabric cluster not configured with cluster protection level security
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SERVICE_FABRIC_CLUSTER
Clouds: AZURE
FID: 60000615
FType: Azure Service Fabric cluster not configured with cluster protection level security
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-service-fabric-cluster-not-configured-with-cluster-protection-level-security

## Description

Azure Service Fabric clusters lacking the cluster protection level security are susceptible to unauthorized access and data breaches. This misconfiguration exposes inter-node communication to eavesdropping and manipulation. Service Fabric's cluster protection level dictates the security of communication between nodes within the cluster. This setting enforces encryption and digital signatures for all node-to-node messages. Failure to do so leaves the cluster vulnerable to attacks like man-in-the-middle attacks, allowing attackers to intercept or alter communication between nodes. This can lead to data exfiltration, service disruption, and complete cluster compromise. The impact of this misconfiguration includes sensitive data exposure, unauthorized access to cluster resources, and potential service disruption or outages. Maintaining a high level of cluster protection is crucial for data integrity and system availability. Enforcing encryption and digital signatures prevents unauthorized access and ensures data confidentiality and authenticity. To remediate this, ensure all Azure Service Fabric clusters are configured with the cluster protection level security. Regularly audit cluster configurations to identify and address any deviations from this best practice. Implement robust monitoring to detect any suspicious activity within the cluster.

## Remediation

Log in to Azure portal Navigate to 'Service Fabric cluster' Click on the reported Service Fabric cluster Select 'Custom fabric settings' under 'Settings' from left panel Make sure a fabric settings in 'Security' section exist with 'ClusterProtectionLevel' property is set to 'EncryptAndSign'. Note: Service Fabric provides three levels of protection (None, Sign and EncryptAndSign) for node-to-node communication using a primary cluster certificate. Set the protection level to ensure that all node-to-node messages are encrypted and digitally signed.
