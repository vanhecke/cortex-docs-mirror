# Alibaba Cloud ECS instance RAM role not enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_INSTANCE
Clouds: ALIBABA_CLOUD
FID: 60000325
FType: Alibaba Cloud ECS instance RAM role not enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ecs-instance-ram-role-not-enabled

## Description

Unauthorized access to Alibaba Cloud Elastic Compute Service (ECS) instances can occur if Resource Access Management (RAM) roles aren't enabled. This misconfiguration allows attackers to potentially compromise the instance using compromised credentials or exploiting weak security settings. ECS instances rely on RAM roles for secure access to Alibaba Cloud services. Without a RAM role, instances might use less secure methods like directly embedded credentials, increasing the risk of unauthorized access and data breaches. Attackers could exploit these insecure methods to gain control of the instance and its associated data. The impact of this misconfiguration includes unauthorized access to the ECS instance, potential data exfiltration, and lateral movement within the cloud environment. Implementing RAM roles ensures secure access control and reduces the attack surface, promoting least privilege and improving overall security posture. To mitigate this, ensure that a RAM role is attached to every ECS instance. Regularly review and update the permissions assigned to the RAM roles, adhering to the principle of least privilege. This involves granting only the necessary permissions required for the instance to function correctly, reducing the potential impact of a compromise.

## Remediation

Manual steps: Alibaba ECS Instance - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, click 'Instances' Select the reported ECS instance Go to 'All Actions' tab, click on 'Attach/Detach RAM Role' under 'Instance Settings' Select a required RAM Role NOTE: If already RAM role is not created create new RAM role and follow the same procedure to attach. Click on 'Confirm'
