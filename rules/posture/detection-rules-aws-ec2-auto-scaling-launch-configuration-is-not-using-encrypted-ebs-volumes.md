# AWS EC2 Auto Scaling Launch Configuration is not using encrypted EBS volumes
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_AUTO_SCALING_LAUNCH_CONFIGURATION
Clouds: AWS
FID: 60000668
FType: AWS EC2 Auto Scaling Launch Configuration is not using encrypted EBS volumes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-auto-scaling-launch-configuration-is-not-using-encrypted-ebs-volumes

## Description

AWS EC2 Auto Scaling Launch Configurations lacking EBS volume encryption pose a significant data security risk. Unencrypted EBS volumes leave sensitive data vulnerable to unauthorized access if the instance is compromised. The Auto Scaling Launch Configuration defines the template for EC2 instances launched by an Auto Scaling group. EBS volumes provide persistent storage for these instances. Failing to enable encryption during launch configuration creation means data stored on these volumes remains unencrypted at rest, increasing the risk of data breaches if the EC2 instance is compromised or its storage is stolen. Data breaches resulting from this misconfiguration can lead to significant financial losses, reputational damage, and regulatory penalties. Encrypting EBS volumes ensures data confidentiality and integrity, protecting against unauthorized access even if an instance is compromised. This is a critical security best practice for data protection. To mitigate this, ensure all EBS volumes within Auto Scaling Launch Configurations are encrypted. During launch configuration creation, explicitly select encryption for all associated EBS volumes. Regularly audit existing launch configurations to identify and remediate any lacking encryption.

## Remediation

Once Auto Scaling Launch Configuration is created you can not modify the encryption for the EBS volumes. To reslove this alert you need copy the reported launch configuration, create new launch template using copied launch configuration data and select the encryption option for EBS vloumes. Later delete the reported launch configuration. To create a new launch template, Log in to AWS console Navigate to the Amazon EC2 dashboard Under 'Auto Scaling' section, select the 'Auto Scaling groups' Click on 'Launch Templates' On 'Launch Templates' page, click on 'Create launch template' Create new lauch template by mentioning all data same as reported launch configuration. Under 'Storage (volumes)', make sure 'Encrypted' set for all EBS volumes you added.
