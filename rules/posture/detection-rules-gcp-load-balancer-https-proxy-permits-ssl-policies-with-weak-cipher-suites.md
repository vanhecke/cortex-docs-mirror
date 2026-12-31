# GCP Load Balancer HTTPS proxy permits SSL policies with weak cipher suites
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_TARGET_HTTPS_PROXY
Clouds: GCP
FID: 60000688
FType: GCP Load Balancer HTTPS proxy permits SSL policies with weak cipher suites
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-load-balancer-https-proxy-permits-ssl-policies-with-weak-cipher-suites

## Description

GCP HTTPS Load balancers configured with SSL policies that permit weak cipher suites undermine secure communication channels, exposing data to potential cryptographic attacks. The Load Balancer HTTPS proxy service, when configured with SSL policies using a minimum TLS version of 1.0 and a Compatible profile, enables insecure cipher suites. This misconfiguration allows negotiation of cryptographically weak connections, making communications susceptible to eavesdropping, data tampering, and man-in-the-middle attacks. Attackers can exploit outdated ciphers to decrypt sensitive data or inject malicious content. The impact of this misconfiguration includes significant data compromise, loss of confidentiality and integrity, and potential regulatory non-compliance. This also leads to reputational damage. Implementing robust SSL policies enforces strong encryption standards, preventing exploitation of cryptographic weaknesses and ensuring the integrity and privacy of transmitted information. To mitigate this risk, configure SSL policies to use at least TLS 1.2. Adopt either the 'MODERN' or 'RESTRICTED' security profiles. Alternatively, use a 'CUSTOM' profile that explicitly disallows weak cipher suites.

## Remediation

The 'GCP default' SSL policy uses a minimum TLS version of 1.0 and a Compatible profile, which allows the broadest range of insecure cipher suites and is not modifiable. If this SSL policy is attached to the target HTTPS Proxy Load Balancer, updating the proxy with a more secured SSL policy is recommended. To create a new SSL policy, refer to the following URL: https://cloud.google.com/load-balancing/docs/use-ssl-policies#creating_ssl_policies To modify the existing insecure SSL policy attached to the Target HTTPS Proxy: Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Click on 'load balancing components view' hyperlink at bottom of page to view target proxies Go to 'TARGET PROXIES' tab and Click on the reported HTTPS target proxy Note the 'Load balancer' name. Click on the hyperlink under 'In use by' Note the 'External IP address' Select Load Balancing (Left Panel) and click on the HTTPS load balancer with same name as previously noted 'Load balancer' name. In frontend section, consider the rule where 'IP:Port' matches the previously noted 'External IP address'. Click on the 'SSL Policy' of the rule. This will take you to the alert causing SSL policy. Click on 'EDIT' Set 'Minimum TLS Version' to TLS 1.2 and set 'Profile' to Modern or Restricted. Alternatively, if you use the profile 'Custom', make sure that the following features are disabled: TLS_RSA_WITH_AES_128_GCM_SHA256 TLS_RSA_WITH_AES_256_GCM_SHA384 TLS_RSA_WITH_AES_128_CBC_SHA TLS_RSA_WITH_AES_256_CBC_SHA TLS_RSA_WITH_3DES_EDE_CBC_SHA Click on 'Save'
