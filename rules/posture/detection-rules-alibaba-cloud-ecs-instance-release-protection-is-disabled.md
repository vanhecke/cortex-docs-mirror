# Alibaba Cloud ECS instance release protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_INSTANCE
Clouds: ALIBABA_CLOUD
FID: 60000323
FType: Alibaba Cloud ECS instance release protection is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ecs-instance-release-protection-is-disabled

## Description

Disabling release protection on Alibaba Cloud Elastic Compute Service (ECS) instances allows accidental or malicious deletion of instances, leading to data loss and service disruption. The ECS instance release protection setting controls whether an instance can be manually deleted. Disabling this protection removes a crucial safeguard against accidental deletion or malicious attacks targeting instance removal. An attacker could delete critical instances, resulting in significant downtime and data loss. Compromised instances can lead to data breaches, service outages, and financial losses. Enabling release protection ensures that instances are not accidentally deleted, preventing potential service disruptions and data loss. This is a critical security measure for maintaining business continuity and protecting sensitive information. Implement release protection on all Pay-As-You-Go ECS instances. Regularly review instance configurations to ensure release protection remains enabled. Consider automating this process to prevent manual misconfiguration. Employ robust access controls to limit who can modify instance settings.

## Remediation

Manual steps: Alibaba ECS Instance - Manual remediation steps: Login to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, click 'Instances' Select the reported ECS instance Go to 'All Actions' tab, click on 'Enable Release Protection' under 'Instance Attributes' Click on 'OK'
