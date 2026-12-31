# Alibaba Cloud SLB listener is configured with SSL policy having TLS version 1.1 or lower
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_LOAD_BALANCER
Clouds: ALIBABA_CLOUD
FID: 60000362
FType: Alibaba Cloud SLB listener is configured with SSL policy having TLS version 1.1 or lower
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-slb-listener-is-configured-with-ssl-policy-having-tls-version-1-1-or-lower

## Description

Alibaba Cloud SLB listeners configured with SSL policies using TLS versions 1.1 or lower represent a significant security risk. These older protocols are vulnerable to known exploits and attacks, compromising the confidentiality and integrity of data transmitted through the load balancer. The SLB listener's SSL policy dictates the encryption protocols used for secure communication. Using outdated TLS versions like 1.1 exposes the listener to various attacks such as man-in-the-middle attacks and downgrade attacks. Attackers can intercept and decrypt sensitive data, leading to data breaches and unauthorized access. A misconfiguration allowing TLS 1.1 or lower exposes sensitive data transmitted through the SLB to eavesdropping and manipulation. Maintaining strong encryption is crucial for protecting sensitive data and ensuring the confidentiality and integrity of communications. Upgrading to TLS 1.2 or higher minimizes the attack surface. To mitigate this risk, immediately upgrade all SLB listeners to use TLS 1.2 or higher as the minimum TLS version in their SSL security policies. Regularly review and update SSL configurations across all SLB listeners to ensure they adhere to the latest security best practices and incorporate the most current TLS versions.

## Remediation

Manual steps: Alibaba Cloud Load Balancer - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Server Load Balancer Click on the reported load balancer In the 'Listeners' tab, Choose HTTPS Listener, Click on 'Configure' In the 'Configure Listener' page, Click on 'Next' In the 'SSL Certificates', Click on 'Modify' for 'Advanced' section For 'TLS Security Policy', Choose TLS 1.2 or later version policy as per your requirement. Click on 'Next' If no changes to Backend Servers and Health Check, Click on 'Next' In 'Submit' section, click on 'Submit'
