# GCP Load balancer HTTPS target proxy configured with default SSL policy instead of custom SSL policy
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_TARGET_HTTPS_PROXY
Clouds: GCP
FID: 60000276
FType: GCP Load balancer HTTPS target proxy configured with default SSL policy instead of custom SSL policy
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-load-balancer-https-target-proxy-configured-with-default-ssl-policy-instead-of-custom-ssl-policy

## Description

Google Cloud Platform (GCP) load balancers using the default SSL policy for HTTPS target proxies are vulnerable to various attacks. Using the default settings exposes the load balancer to outdated or insecure cipher suites and TLS versions, increasing the risk of exploits like man-in-the-middle attacks or session hijacking. The service affected is the GCP load balancer's HTTPS target proxy configuration. The default SSL policy lacks granular control over encryption settings, leaving the system susceptible to known vulnerabilities. Attackers could exploit weak ciphers or protocols to intercept traffic, decrypt sensitive data, or perform other malicious actions. A misconfiguration in the SSL policy exposes sensitive data transmitted to and from the load balancer. Utilizing a custom SSL policy allows administrators to specify strong, up-to-date cipher suites and TLS versions, minimizing the attack surface and improving overall security posture. This proactive approach ensures compliance with security best practices and minimizes risk. To mitigate this, configure a custom SSL policy for each HTTPS target proxy. Define specific cipher suites and TLS versions, prioritizing strong and modern options. Regularly update the custom policy to incorporate the latest security recommendations and address emerging threats. This ensures the load balancer maintains a high level of security.

## Remediation

Manual steps: Google Cloud Load Balancer Target HTTPS Proxy - Manual remediation steps: Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Click on 'advanced menu' hyperlink to view target proxies Click on 'Target proxies' tab Click on the reported HTTPS target proxy Click on the hyperlink under 'URL map' Click on the 'EDIT' button Select 'Frontend configuration', Click on HTTPS protocol rule For 'SSL policy', choose any custom SSL policy other than 'GCP default' Click on 'Done' Click on 'Update'
