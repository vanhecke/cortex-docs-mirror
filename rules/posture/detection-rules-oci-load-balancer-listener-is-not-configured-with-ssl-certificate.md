# OCI Load balancer listener is not configured with SSL certificate
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60000941
FType: OCI Load balancer listener is not configured with SSL certificate
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-listener-is-not-configured-with-ssl-certificate

## Description

Load balancers lacking SSL certificates on their listeners present a significant security risk. Untrusted connections allow eavesdropping on sensitive data transmitted between clients and the load balancer. OCI Load Balancers utilize listeners to manage incoming traffic. A listener without an SSL certificate enables unencrypted communication. This misconfiguration exposes data in transit to interception and compromise by malicious actors, potentially leading to data breaches and unauthorized access. The impact of this misconfiguration includes exposure of sensitive data, leading to potential data breaches, regulatory non-compliance, and reputational damage. Enforcing SSL encryption ensures data confidentiality and integrity, protecting against unauthorized access and eavesdropping. To mitigate this, ensure all load balancer listeners are configured with valid SSL certificates. Regularly review and update certificates to prevent expiration. Implement strong certificate management practices and monitor for any unencrypted listener configurations.

## Remediation

To configure SSL to your Load balancer listener follow below URLs details: For adding certificate - https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/create_certificate.htm For editing listener - https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managinglisteners_topic-Editing_Listeners.htm
