# AWS Elastic Load Balancer v2 (ELBv2) with deletion protection disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000958
FType: AWS Elastic Load Balancer v2 (ELBv2) with deletion protection disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-with-deletion-protection-disabled

## Description

AWS Elastic Load Balancers v2 (ELBv2) can lead to application downtime and service disruption due to accidental deletion disabled. This misconfiguration exposes applications to outages and potential data loss. AWS ELBv2s distribute incoming traffic across multiple targets, enhancing application availability and fault tolerance. Disabling deletion protection removes a crucial safeguard against accidental or malicious removal. Without this protection, unauthorized users or accidental actions could delete the load balancer, rendering the associated applications inaccessible. This could lead to significant service disruption and potential data breaches if sensitive data is processed through the affected applications. The impact of an AWS ELBv2 deletion is application downtime and potential data loss, negatively affecting business operations and potentially violating compliance requirements. Enabling deletion protection ensures that the load balancer cannot be easily removed, preventing unintended outages and maintaining application availability. This mitigates risks associated with accidental or malicious deletions. To remediate this misconfiguration, enable deletion protection on all AWS ELBv2 instances. Regularly review and update the list of protected load balancers to ensure that only intended ones are protected. Implementing this best practice reduces the risk of accidental deletion and improves the overall security posture.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: To enable deletion protection on load balancer: Sign in to the AWS Console. Select the Region from the top navigation bar, choose the AWS Region where reported Load Balancer is located. Navigate to the EC2 Dashboard. In the left navigation pane, scroll down and click on 'Load Balancers' under 'Load Balancing' section. Click on the name of the load balancer that is reported. On the 'Attributes' tab, choose 'Edit' On the Edit load balancer attributes page, enable the 'Deletion protection' under the 'Protection' section. Click on 'Save Changes' to save your changes.
