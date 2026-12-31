# Azure Application Gateway WAF policy is not enabled in prevention mode
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_GATEWAY_WAF_POLICY
Clouds: AZURE
FID: 60000922
FType: Azure Application Gateway WAF policy is not enabled in prevention mode
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-gateway-waf-policy-is-not-enabled-in-prevention-mode

## Description

Azure Application Gateways with WAF policies not enabled in prevention mode present a significant security risk. Failure to enable prevention mode leaves applications vulnerable to malicious traffic. Application Gateway Web Application Firewall (WAF) policies offer two modes: detection and prevention. Detection mode only logs malicious traffic without blocking it, useful for testing but insufficient for production environments. Prevention mode actively blocks malicious requests, protecting applications from attacks such as cross-site scripting (XSS) and SQL injection. Operating in detection mode allows malicious actors to compromise the application. The impact of this misconfiguration is direct exposure to various attacks. Prevention mode is crucial for mitigating risks and ensuring the application's security posture. Malicious actors can exploit this weakness to gain unauthorized access, steal data, or disrupt services. To remediate, ensure all Azure Application Gateway WAF policies are configured in prevention mode. Regularly review and update WAF rules to address emerging threats. Implement robust logging and monitoring to detect any bypass attempts. Employ a layered security approach, combining WAF with other security controls.

## Remediation

Manual steps: Azure Application Gateway WAF Policy - Manual remediation steps: Log in to Azure Portal Navigate to 'Web Application Firewall policies (WAF)' dashboard Click on the reported WAF policy In 'Overview' section, Click on 'Switch to prevention mode'. NOTE: Define managed rule or custom rules properly as per your business requirement before transitioning to Prevention mode. This can help in unexpected blocked traffic.
