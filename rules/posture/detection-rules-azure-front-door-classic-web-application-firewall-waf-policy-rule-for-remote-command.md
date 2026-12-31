# Azure Front Door (Classic) Web application firewall (WAF) policy rule for Remote Command Execution is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_FRONT_DOOR_WAF_POLICY
Clouds: AZURE
FID: 60000637
FType: Azure Front Door (Classic) Web application firewall (WAF) policy rule for Remote Command Execution is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-front-door-classic-web-application-firewall-waf-policy-rule-for-remote-command

## Description

Azure Front Door Web Application Firewall (WAF) policies lacking the enabled 'Remote Command Execution' rule present a significant security risk. This misconfiguration allows attackers to potentially execute arbitrary commands on the targeted web application. The 'Remote Command Execution' rule within Azure Front Door WAF is crucial for protecting web applications from attacks exploiting vulnerabilities like Log4j. Disabling this rule removes a critical layer of defense, increasing the risk of successful remote code execution and subsequent data breaches or server compromise. Attackers could leverage this misconfiguration to gain unauthorized access and control. The impact of this misconfiguration is potentially severe, ranging from data exfiltration and service disruption to complete system compromise. Maintaining the 'Remote Command Execution' rule enabled ensures proactive defense against known attack vectors, significantly reducing the attack surface and mitigating the risk of exploitation. Implementing this best practice enhances the overall security posture of the web application. To remediate this, ensure the 'Remote Command Execution (944240)' rule is enabled within your Azure Front Door WAF policy's managed rules. Regularly review and update WAF rules to incorporate the latest security updates and address emerging threats. Proactive monitoring of WAF logs for suspicious activity is also recommended.

## Remediation

Log in to the Azure portal Select 'All services' > 'Web Application Firewall policies (WAF)' Click on the reported Web Application Firewall policies (WAF) policy Click on the 'Managed rules' from the left panel Search '944240' rule from search bar and Select rule Click on the 'Enable' to enable rule
