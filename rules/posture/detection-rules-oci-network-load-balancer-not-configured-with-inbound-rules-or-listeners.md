# OCI Network Load Balancer not configured with inbound rules or listeners
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_NETWORKLOADBALANCER
Clouds: OCI
FID: 60000949
FType: OCI Network Load Balancer not configured with inbound rules or listeners
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-network-load-balancer-not-configured-with-inbound-rules-or-listeners

## Description

Network Load Balancers lacking inbound rules or listeners present a significant security misconfiguration, preventing them from receiving and routing traffic. Oracle Cloud Infrastructure (OCI) Network Load Balancers rely on inbound rules and listeners to direct incoming traffic. Without these, the load balancer is inaccessible, effectively disabling its intended functionality. Attackers could exploit this misconfiguration by targeting applications dependent on the load balancer, causing denial-of-service conditions or potentially gaining unauthorized access if other vulnerabilities exist. The impact of this misconfiguration is the complete unavailability of the services relying on the affected Network Load Balancers. Proper configuration ensures that only authorized traffic reaches the backend instances, enhancing the overall security posture. This best practice prevents service disruption and mitigates potential attacks. To remediate, ensure each Network Load Balancer has at least one listener defined and associated inbound security list rules permitting necessary traffic. Regularly review and update these rules to reflect current application needs and security best practices. Employ a robust change management process to prevent accidental misconfigurations.

## Remediation

To configure the OCI Network Load Balancers with inbound rules and listeners, refer to the following documentation: https://docs.cloud.oracle.com/iaas/Content/Security/Reference/configuration_tasks.htm#lb-enable-traffic
