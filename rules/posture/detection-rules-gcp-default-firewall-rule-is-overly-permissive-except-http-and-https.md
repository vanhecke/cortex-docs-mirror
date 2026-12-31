# GCP Default Firewall rule is overly permissive (except http and https)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000072
FType: GCP Default Firewall rule is overly permissive (except http and https)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-default-firewall-rule-is-overly-permissive-except-http-and-https

## Description

GCP Default firewall rules overly permissive, allowing unrestricted inbound traffic to resources. This misconfiguration exposes them to potential attacks from untrusted IP ranges, significantly increasing the attack surface. GCP default firewall rules apply to all resources by default, unless superseded by custom rules. Not adhering to best practices by maintaining these rules exposes resources to unrestricted ingress access. This misconfiguration allows untrusted IP addresses to initiate connections to services, potentially leading to unauthorized access, data exfiltration, or service disruption. Attackers could exploit exposed services, gaining an initial foothold into the environment. The impact of such a misconfiguration includes unauthorized data access, system compromise, and potential resource abuse. Without granular control, any service exposed on a resources could be targeted and exploited. Adopting a least privilege approach for firewall rules ensures that only necessary traffic reaches specific services, significantly reducing the attack surface and enhancing overall security posture. To mitigate this risk, remove or modify overly permissive default firewall rules. Implement new, more restrictive ingress firewall rules that explicitly permit only required ports and protocols from trusted IP ranges. Ensure each rule is scoped to the minimum necessary resources and traffic, following the principle of least privilege. Regularly review and update firewall configurations to adapt to changing operational needs.

## Remediation

Manual steps: Google VPC Firewall Rule - Manual remediation steps: Login to GCP Console Navigate to 'VPC network' Under service 'NETWORKING' Click on section 'Firewall' on left panel For the 'default' rule, filter the list by the 'default' name prefix. select all the rules which start with 'default-' (except http, https) and click on 'DELETE' icon On pop-up window, click on 'DELETE'
