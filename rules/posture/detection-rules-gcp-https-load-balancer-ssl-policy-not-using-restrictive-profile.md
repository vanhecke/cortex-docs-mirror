# GCP HTTPS Load balancer SSL Policy not using restrictive profile
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_TARGET_HTTPS_PROXY
Clouds: GCP
FID: 60000277
FType: GCP HTTPS Load balancer SSL Policy not using restrictive profile
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-https-load-balancer-ssl-policy-not-using-restrictive-profile

## Description

Google Cloud Platform (GCP) HTTPS load balancers using non-restrictive SSL profiles pose a significant security risk. These load balancers lack the robust security features offered by restrictive profiles, increasing vulnerability to attacks exploiting outdated or insecure SSL/TLS protocols. GCP HTTPS load balancers utilize SSL policies to define the cipher suites and protocols used during SSL/TLS handshakes. A non-restrictive profile enables older, less secure protocols and cipher suites, making the load balancer susceptible to various attacks such as man-in-the-middle attacks or downgrade attacks. This misconfiguration exposes sensitive data transmitted through the load balancer to interception and compromise. The impact of this misconfiguration is the potential exposure of sensitive data, leading to data breaches, loss of confidentiality, and reputational damage. Implementing a restrictive SSL policy profile mitigates these risks by enforcing the use of only strong and up-to-date cryptographic algorithms, minimizing the attack surface. To remediate this, configure all GCP HTTPS load balancers to utilize the 'RESTRICTED' SSL policy profile. Regularly review and update SSL policies to ensure they remain aligned with best practices and security recommendations. This proactive approach strengthens the security posture of the load balancer and protects against evolving threats.

## Remediation

Manual steps: Google Cloud Load Balancer Target HTTPS Proxy - Manual remediation steps: Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Click on 'advanced menu' hyperlink to view target proxies Click on 'Target proxies' tab Click on the reported HTTPS target proxy Click on the hyperlink under 'URL map' Click on the 'EDIT' button Select 'Frontend configuration', Click on HTTPS protocol rule Select SSL policy which uses the RESTRICTED/CUSTOM profile or if no SSL policy is already present then create a new SSL policy with RESTRICTED as Profile. NOTE: If you choose CUSTOM as profile then make sure you are using profile features equally restrictive as the RESTRICTED profile or more than the RESTRICTED profile. Click on 'Done' Click on 'Update'
