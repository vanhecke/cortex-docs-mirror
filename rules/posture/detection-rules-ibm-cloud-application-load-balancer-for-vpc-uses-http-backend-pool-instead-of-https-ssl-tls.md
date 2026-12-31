# IBM Cloud Application Load Balancer for VPC uses HTTP backend pool instead of HTTPS (SSL & TLS)
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_LOAD_BALANCER_VPC_LOAD_BALANCER
Clouds: IBM_CLOUD
FID: 60000751
FType: IBM Cloud Application Load Balancer for VPC uses HTTP backend pool instead of HTTPS (SSL & TLS)
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1040 (T1040)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-application-load-balancer-for-vpc-uses-http-backend-pool-instead-of-https-ssl-tls

## Description

An IBM Cloud Application Load Balancer for VPC forwards client requests to backend pools, and each pool declares the protocol the load balancer uses when it connects to the pool members. This backend protocol is configured separately from the listener protocol that faces the client, so a load balancer can terminate TLS at the front and still speak plaintext to its backends. This policy identifies application load balancers in the online operating state that have at least one backend pool whose protocol is not HTTPS. The check reads the profile family and operating status so that only live application load balancers are assessed, then inspects the protocol on every backend pool attached to each one. When the backend protocol is not HTTPS, traffic between the load balancer and the application servers crosses the network unencrypted even though the client-facing connection may be secure. Session cookies, authentication tokens, API keys and personal data are therefore exposed to anyone able to observe traffic inside the VPC, including a workload that has been compromised on a neighbouring subnet. This breaks end-to-end encryption and defeats the assumption, common in compliance regimes, that sensitive data is encrypted at every hop rather than only at the perimeter. As a remediation, configure the backend members to serve TLS and change the affected pool protocol to HTTPS, supplying certificates that the load balancer will accept. Verify that the pool members return to a healthy state after the change and that application latency remains within expected bounds.

## Remediation

Manual steps: IBM Load Balancer VPC Load Balancer - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'Infrastructure', then 'Network' and then 'Load balancers' Select the 'Load balancer' reported in the alert Under 'Back-end pools' tab, click on three dots on the right corner of a row with 'Pool protocol' other than HTTPS, and click on 'Edit'. In the 'Pool details' tab, under 'Details' section, click on 'Edit'. Under 'Protocol' dropdown, select 'HTTPS'. Click on 'Save'
