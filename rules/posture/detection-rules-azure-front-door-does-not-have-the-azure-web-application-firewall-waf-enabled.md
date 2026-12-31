# Azure Front Door does not have the Azure Web application firewall (WAF) enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_FRONT_DOOR
Clouds: AZURE
FID: 60000638
FType: Azure Front Door does not have the Azure Web application firewall (WAF) enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-front-door-does-not-have-the-azure-web-application-firewall-waf-enabled

## Description

Azure Front Doors lacking Azure Web Application Firewall (WAF) enablement presents a significant security risk. Untrusted IP addresses can directly access the Front Door, bypassing crucial security layers. Azure Front Door acts as a reverse proxy and load balancer, directing traffic to backend applications. Disabling WAF removes a critical defense against common web application attacks like SQL injection, cross-site scripting (XSS), and cross-site request forgery (CSRF). Without WAF, attackers can easily exploit application vulnerabilities, leading to data breaches, service disruptions, and reputational damage. The impact of this misconfiguration includes direct exposure of backend applications to malicious traffic, potentially resulting in data exfiltration, application compromise, and denial-of-service attacks. Enabling WAF provides a robust defense mechanism, filtering malicious requests before they reach the application. To mitigate this risk, enable the Azure WAF on all Azure Front Doors. Configure WAF rules to define specific criteria for blocking malicious traffic based on IP addresses, request patterns, or other relevant factors. Regularly review and update WAF rules to adapt to evolving threat landscapes.

## Remediation

Log in to the Azure portal Select 'All services' > 'Front Doors' Click on the reported Front Door Click on the 'Web application firewall' from the left panel Select the frontend to attach WAF policy and Click on 'Apply Policy' In 'Associate a Waf policy' dialog, select appropriate enabled WAF policy from the 'Policy' dropdown. Click on 'Add' Click on 'Save' to save your changes
