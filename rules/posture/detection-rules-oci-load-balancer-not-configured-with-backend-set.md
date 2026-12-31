# OCI Load Balancer not configured with backend set
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60000950
FType: OCI Load Balancer not configured with backend set
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-not-configured-with-backend-set

## Description

An OCI Load Balancer lacking a configured backend set presents a significant risk. A properly configured backend set is essential for distributing incoming traffic and monitoring the health of backend servers. Without it, the Load Balancer cannot fulfill its intended function, leaving backend services exposed and potentially vulnerable. OCI Load Balancers route traffic to backend servers defined within a backend set. This set includes the load balancing and health check policies, and a list of those servers. Without a defined backend set, the Load Balancer cannot direct incoming traffic, leading to service unavailability or unexpected routing to untrusted servers. This misconfiguration exposes the backend services to unauthorized access and potential compromise. The impact of this misconfiguration is complete service disruption. Attackers could exploit this to bypass security controls or launch attacks against exposed backend servers. A properly configured backend set ensures that only authorized and healthy servers receive traffic, enhancing service reliability and security. To mitigate this, ensure each OCI Load Balancer has at least one backend set properly configured. This includes defining a load balancing policy, a health check policy, and a list of backend servers. Regularly review and update the backend set configuration to reflect changes in the backend infrastructure and security requirements. Implement monitoring to detect any unauthorized changes to the Load Balancer configuration.

## Remediation

To configure the OCI Load Balancers with backend sets, refer to the following documentation: https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managingbackendsets_topic-Creating_Backend_Sets.htm#top
