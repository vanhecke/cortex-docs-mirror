# IBM Cloud Application Load Balancer for VPC not configured with HTTPS Listeners
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_LOAD_BALANCER_VPC_LOAD_BALANCER
Clouds: IBM_CLOUD
FID: 60000771
FType: IBM Cloud Application Load Balancer for VPC not configured with HTTPS Listeners
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1040 (T1040)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-application-load-balancer-for-vpc-not-configured-with-https-listeners

## Description

An IBM Cloud Application Load Balancer for VPC accepts client connections through listeners, each bound to a port and a protocol. A listener may terminate TLS by using the HTTPS protocol, or it may serve plaintext over HTTP or TCP. A plaintext listener can be configured with an https_redirect policy that immediately sends clients to an equivalent HTTPS listener instead of serving content. This policy identifies load balancers that have at least one listener which is neither using HTTPS nor configured with an HTTPS redirect. The check inspects every listener attached to each load balancer and reports those where the protocol is not HTTPS and no https_redirect is present. A listener that serves plaintext exposes everything it carries to interception and modification in transit. Session cookies, authentication tokens, API keys and personal data travel in the clear and can be captured by anyone positioned on the network path, and an active attacker can alter responses to inject content into the application. Because no redirect is configured, clients that connect over the plaintext port are never moved to a secure channel, so the exposure is the normal behaviour of the service rather than an edge case. As a remediation, add an HTTPS listener with a valid certificate from IBM Cloud Certificate Manager or Secrets Manager, then either remove the plaintext listener or attach an https_redirect policy to it so that all plaintext connections are redirected. Verify afterward that clients reaching the original port arrive on the encrypted listener.

## Remediation

Manual steps: IBM Load Balancer VPC Load Balancer - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Load balancers' Select the 'Load balancers' reported in the alert Under 'Front-end listeners' tab, click on three dots on the right corner of a row containing listener with protocol other than HTTPS. Then click on 'Edit'. If the protocol is 'TCP', please delete the listener by clicking on three dots on the right corner. Then click on 'Delete'. Click on 'Create listener'. In the 'Edit front-end listener' screen, select 'HTTPS' from the 'Protocol' dropdown. Under 'Secrets Manager' please select an instance and select an SSL 'Certificate'. Make sure that the load balancer is authorised to access the SSL certificate. Click on 'Save'
