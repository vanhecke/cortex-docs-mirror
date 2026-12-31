# AWS EC2 instance not configured with Instance Metadata Service v2 (IMDSv2)
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60000547
FType: AWS EC2 instance not configured with Instance Metadata Service v2 (IMDSv2)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-instance-not-configured-with-instance-metadata-service-v2-imdsv2

## Description

AWS EC2 instances lacking Instance Metadata Service v2 (IMDSv2) are susceptible to unauthorized access of sensitive metadata. Using IMDSv1 exposes instances to various attacks through easily exploitable misconfigurations. The Instance Metadata Service provides metadata about the EC2 instance, including security credentials. IMDSv1 uses a simple HTTP request, making it vulnerable to attacks such as session hijacking and credential theft. Failure to use IMDSv2 exposes the instance to compromise via techniques like SSRF, potentially leading to further lateral movement within the environment. Compromise of instance metadata can result in unauthorized access to the instance and sensitive data it holds, leading to data breaches, service disruptions, and potential financial losses. IMDSv2 mitigates these risks with its session-based authentication mechanism. Enable IMDSv2 for all EC2 instances. Restrict access to instance metadata by using strong authentication mechanisms and regularly review and update instance configurations. Consider implementing additional security controls such as network segmentation and intrusion detection systems to further enhance security posture.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Refer 'Configure instance metadata options for existing instances' section from follwoing URL https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html NOTE: Make a precaution before you enforce the use of IMDSv2, as applications or agents that use IMDSv1 for instance metadata access will break.
