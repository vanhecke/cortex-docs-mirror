# Azure Network Security Group having Inbound rule overly permissive to HTTP(S) traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000967
FType: Azure Network Security Group having Inbound rule overly permissive to HTTP(S) traffic
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-having-inbound-rule-overly-permissive-to-http-s-traffic

## Description

Overly permissive inbound rules in Azure Network Security Groups (NSGs) allowing HTTP(S) traffic from untrusted sources pose a significant security risk. These rules increase the attack surface of Virtual Machines, potentially leading to unauthorized access and data breaches. Azure NSGs control network traffic to Virtual Machines using rules that specify allowed sources, ports, and protocols. Allowing unrestricted HTTP(S) access exposes applications to attacks from any IP address, bypassing essential security controls. This misconfiguration could enable attackers to scan for vulnerabilities, inject malicious code, or exfiltrate sensitive data. The impact of this misconfiguration could range from minor service disruptions to complete system compromise and significant data loss. Restricting HTTP(S) access to only trusted IP addresses is crucial for maintaining the confidentiality, integrity, and availability of resources. To mitigate this risk, implement the principle of least privilege. Configure NSGs to allow inbound HTTP(S) traffic only from explicitly trusted IP addresses or ranges. Regularly review and update NSG rules, removing any unnecessary or overly permissive entries.

## Remediation

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact on your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses and Port ranges OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
