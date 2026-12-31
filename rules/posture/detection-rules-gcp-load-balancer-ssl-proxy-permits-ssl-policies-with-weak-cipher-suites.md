# GCP Load Balancer SSL proxy permits SSL policies with weak cipher suites
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_TARGET_SSL_PROXY
Clouds: GCP
FID: 60000687
FType: GCP Load Balancer SSL proxy permits SSL policies with weak cipher suites
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-load-balancer-ssl-proxy-permits-ssl-policies-with-weak-cipher-suites

## Description

GCP load balancers allowing SSL policies with weak cipher suites pose a significant security risk, enabling attackers to potentially intercept sensitive data. The load balancer's SSL proxy configuration dictates the permitted cipher suites. Using weak cipher suites like those listed (TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_256_GCM_SHA384, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_256_CBC_SHA, TLS_RSA_WITH_3DES_EDE_CBC_SHA etc.) allows attackers to exploit known vulnerabilities in older encryption methods, leading to data breaches and unauthorized access. This misconfiguration exposes applications and sensitive data transmitted through the load balancer to various attacks like man-in-the-middle attacks. Successful exploitation of this misconfiguration results in data breaches, confidentiality loss, and potential regulatory non-compliance. Enforcing strong cipher suites protects against known vulnerabilities and ensures only secure communication channels are used. The MODERN and RESTRICTED profiles, or a custom profile excluding weak ciphers, provide robust security. To mitigate this risk, enforce strong cipher suites by configuring the load balancer's SSL proxy to use at least TLS 1.2 with the MODERN or RESTRICTED profile. Alternatively, create a custom profile explicitly excluding the listed weak cipher suites. Regularly review and update SSL policies to incorporate the latest security best practices and address newly discovered vulnerabilities.

## Remediation

Manual steps: Google Compute Engine Target SSL Proxy - Manual remediation steps: If the target SSL Proxy Load Balancer does not have any SSL policy configured, updating the proxy with either a new or an existing secured SSL policy is recommended. The 'GCP default' SSL policy uses a minimum TLS version of 1.0 and a Compatible profile, which allows the broadest range of insecure cipher suites and is not modifiable. If this SSL policy is attached to the target SSL Proxy Load Balancer, updating the proxy with a more secured SSL policy is recommended. To create a new SSL policy, refer to the following URL: https://cloud.google.com/load-balancing/docs/use-ssl-policies#creating_ssl_policies To modify the existing insecure SSL policy attached to the Target SSL Proxy: Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Click on 'load balancing components view' hyperlink at bottom of page to view target proxies Go to 'TARGET PROXIES' tab and Click on the reported SSL target proxy Note the 'Backend service' name. Click on the hyperlink under 'In use by' Note the 'External IP address' Select Load Balancing (Left Panel) and click on the SSL load balancer with same name as previously noted 'Backend service' name. In frontend section, consider the rule where 'IP:Port' matches the previously noted 'External IP address'. Click on the 'SSL Policy' of the rule. This will take you to the alert causing SSL policy. Click on 'EDIT' Set 'Minimum TLS Version' to TLS 1.2 and set 'Profile' to Modern or Restricted. Alternatively, if you use the profile 'Custom', make sure that the following features are disabled: TLS_RSA_WITH_AES_128_GCM_SHA256 TLS_RSA_WITH_AES_256_GCM_SHA384 TLS_RSA_WITH_AES_128_CBC_SHA TLS_RSA_WITH_AES_256_CBC_SHA TLS_RSA_WITH_3DES_EDE_CBC_SHA Click on 'Save'
