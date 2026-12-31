# OCI Load balancer backend set not configured with SSL certificate
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60000963
FType: OCI Load balancer backend set not configured with SSL certificate
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-backend-set-not-configured-with-ssl-certificate

## Description

Load balancers lacking SSL certificates on their backend sets expose sensitive data to interception and attacks. Data transmitted between the load balancer and backend servers remains unencrypted, increasing the risk of data breaches. Oracle Cloud Infrastructure (OCI) Load Balancers route traffic to backend servers. A misconfiguration occurs when a backend set lacks an SSL certificate, disabling encryption for communication between the load balancer and its associated servers. This allows attackers to intercept sensitive data transmitted between these components, leading to data breaches and potential compromises. The impact of this misconfiguration is significant, resulting in a lack of data confidentiality and integrity. Sensitive data becomes vulnerable to eavesdropping and manipulation. Implementing SSL encryption between the load balancer and backend servers is crucial for protecting data in transit. This best practice ensures data privacy and security, mitigating the risk of breaches and maintaining compliance standards. To remediate this, ensure that all backend sets associated with OCI Load Balancers have valid SSL certificates configured. Regularly review and update certificates to prevent expiry. Implement robust key management practices to protect private keys associated with the certificates.

## Remediation

To configure SSL to your Load balancer backend set follow below URLs details: For adding certificate - https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managingcertificates.htm#configuringSSLhandling For editing backend set - https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managingbackendsets.htm#UpdateBackendSet
