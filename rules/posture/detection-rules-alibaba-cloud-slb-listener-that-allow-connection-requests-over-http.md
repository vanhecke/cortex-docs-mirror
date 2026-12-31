# Alibaba Cloud SLB listener that allow connection requests over HTTP
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_LOAD_BALANCER
Clouds: ALIBABA_CLOUD
FID: 60000360
FType: Alibaba Cloud SLB listener that allow connection requests over HTTP
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-slb-listener-that-allow-connection-requests-over-http

## Description

Unencrypted communication via HTTP on Alibaba Cloud SLB listeners exposes applications to various attacks. Using HTTP allows attackers to intercept sensitive data transmitted between clients and the load balancer, facilitating data breaches and man-in-the-middle attacks. Alibaba Cloud SLB listeners offer the option to accept connections using either HTTP or HTTPS. Choosing HTTP over HTTPS disables encryption, making the communication channel vulnerable. Attackers can easily eavesdrop on the traffic, potentially stealing credentials, session tokens, or other sensitive information. This misconfiguration exposes applications and underlying infrastructure to significant security risks. The impact of this misconfiguration could lead to data breaches, account compromise, and disruption of services. Implementing HTTPS ensures data confidentiality and integrity. Encrypting communication protects sensitive information from unauthorized access and reduces the risk of various attacks. Enforcing HTTPS is a fundamental security best practice for all web applications. To mitigate this, configure all Alibaba Cloud SLB listeners to accept only HTTPS connections. Disable or remove any HTTP listeners. Regularly review and audit SLB listener configurations to ensure that only HTTPS is enabled. Implement robust logging and monitoring to detect and respond promptly to any unauthorized access attempts.

## Remediation

Manual steps: Alibaba Cloud Load Balancer - Manual remediation steps: Once Load balancer listener created we can not modify its protocol. So to resolve this alert, delete the existing HTTP Listener and create a new listener with HTTPS protocol. To create a new HTTPS Listener follow: Log in to Alibaba Cloud Portal Go to Server Load Balancer Click on the reported load balancer In the 'Listeners' tab, click on 'Add Listener' Select 'Select Listener Protocol' as 'HTTPS' and other parameters as per your requirement. Click on 'Next' Choose 'SSL Certificates', 'Backend Servers' and 'Health Check' sections parameters accordingly and Click on 'Submit' To delete existing HTTP Listener follow: Log in to Alibaba Cloud Portal Go to Server Load Balancer Click on the reported load balancer In the 'Listeners' tab, Choose HTTP Listener, Click on 'More' and select 'Remove' Click on 'OK'
