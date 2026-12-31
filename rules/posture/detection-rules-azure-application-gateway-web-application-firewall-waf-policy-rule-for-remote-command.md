# Azure Application Gateway Web application firewall (WAF) policy rule for Remote Command Execution is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_GATEWAY_WAF_POLICY
Clouds: AZURE
FID: 60000636
FType: Azure Application Gateway Web application firewall (WAF) policy rule for Remote Command Execution is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-gateway-web-application-firewall-waf-policy-rule-for-remote-command

## Description

Azure Application Gateways with disabled 'Remote Command Execution' WAF rules present a significant security risk. Disabling this crucial rule leaves applications vulnerable to remote command execution attacks. Application Gateways utilize Web Application Firewalls (WAFs) to filter malicious traffic. The 'Remote Command Execution (944240)' rule within managed rules is specifically designed to detect and block attempts to execute commands remotely on the server. Disabling this rule bypasses a critical layer of protection, allowing attackers to potentially compromise the gateway and underlying infrastructure. A successful attack could lead to data breaches, service disruptions, and complete system compromise. Maintaining this rule enabled is vital for mitigating the risk of remote command execution attacks and protecting the confidentiality, integrity, and availability of application resources. Enable the 'Remote Command Execution (944240)' rule within your Azure Application Gateway WAF policies. Regularly review and update WAF rules to incorporate the latest security updates and address emerging threats.

## Remediation

Manual steps: Azure Application Gateway WAF Policy - Manual remediation steps: Log in to the Azure portal Select 'All services' > 'Web Application Firewall policies (WAF)' Click on the reported Web Application Firewall policies (WAF) policy Click on the 'Managed rules' from the left panel Search for '944240' in Managed rule sets and Select rule Click on the 'Enable' to enable rule Click on 'Save' to save your changes
