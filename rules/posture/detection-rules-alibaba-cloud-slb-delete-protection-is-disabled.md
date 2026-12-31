# Alibaba Cloud SLB delete protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_LOAD_BALANCER
Clouds: ALIBABA_CLOUD
FID: 60000366
FType: Alibaba Cloud SLB delete protection is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-slb-delete-protection-is-disabled

## Description

Disabling delete protection on Alibaba Cloud Server Load Balancers (SLBs) exposes them to accidental or malicious deletion, leading to service disruption and data loss. SLBs are critical infrastructure components routing traffic to backend servers; their unexpected removal causes significant outages. Disabling this protection removes a crucial safeguard against both human error and potentially malicious actors. The service setting, 'delete protection', within the Alibaba Cloud SLB configuration controls whether an SLB instance can be deleted. Disabling this setting removes a key control preventing unintended deletion. A compromised account or insider threat could easily delete critical SLBs, resulting in significant service downtime and potential data loss, impacting business operations and customer experience. The impact of this misconfiguration includes complete loss of SLB functionality, resulting in application unavailability and potential data loss depending on the SLB's role. Maintaining delete protection ensures business continuity and minimizes the risk of accidental or malicious deletion. It provides an extra layer of security, reducing the likelihood of an incident impacting service availability. To mitigate this misconfiguration, ensure 'delete protection' is enabled on all Alibaba Cloud SLBs. Regularly review SLB configurations to verify this setting remains active. Implement strong access controls and multi-factor authentication to prevent unauthorized access and deletion. Consider using automation tools to enforce this configuration consistently across all SLBs.

## Remediation

Manual steps: Alibaba Cloud Load Balancer - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Server Load Balancer Select the reported Server Load Balancer instance In the Instance Details tab, under 'Instance Information' section Click on 'Enable Deletion Protection'
