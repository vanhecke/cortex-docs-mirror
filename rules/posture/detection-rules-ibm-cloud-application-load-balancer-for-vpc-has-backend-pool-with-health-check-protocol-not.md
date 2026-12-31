# IBM Cloud Application Load Balancer for VPC has backend pool with health check protocol not configured with HTTPS
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_LOAD_BALANCER_VPC_LOAD_BALANCER
Clouds: IBM_CLOUD
FID: 60000764
FType: IBM Cloud Application Load Balancer for VPC has backend pool with health check protocol not configured with HTTPS
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1040 (T1040)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-application-load-balancer-for-vpc-has-backend-pool-with-health-check-protocol-not

## Description

An IBM Cloud Application Load Balancer for VPC distributes traffic across backend pools and continuously probes pool members with a health monitor to decide which members are eligible to receive requests. The health monitor has its own protocol, configured independently of the protocol used for application traffic, and it may be set to TCP, HTTP or HTTPS. This policy identifies application load balancers in the online operating state that have at least one backend pool whose health monitor protocol is not HTTPS. The check reads the profile family and operating status so that only live application load balancers are assessed, then inspects every backend pool attached to each one. A health probe that does not use HTTPS travels unencrypted across the network between the load balancer and the backend members. The probe and its response reveal application paths, status codes and backend availability to anyone able to observe the traffic, which maps the internal service topology for an attacker. A probe that is not authenticated and encrypted can also be answered by an impostor, allowing a malicious endpoint to be reported as healthy and brought into rotation to receive production traffic. As a remediation, change the health monitor on each affected backend pool to use the HTTPS protocol, supplying the health check path and port that the backend exposes over TLS. Confirm that backend members present a valid certificate on that port, then verify that all members return to a healthy state after the change.

## Remediation

Manual steps: IBM Load Balancer VPC Load Balancer - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Load balancers' Select the 'Load balancers' reported in the alert Under 'Back-end pools' tab, click on three dots on the right corner of a row containing back-end pool with health check protocol other than HTTPS. Then click on 'Edit' In the 'Edit back-end pool' screen, under 'Health check' section, select 'HTTPS' from the 'Health protocol' dropdown. Click on 'Save'
