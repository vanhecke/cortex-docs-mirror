# AWS EC2 Instance IAM Role not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60000185
FType: AWS EC2 Instance IAM Role not enabled
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-instance-iam-role-not-enabled

## Description

EC2 instances lacking associated IAM roles present a significant security risk, allowing instances to operate with potentially excessive privileges or without proper authentication. This misconfiguration exposes sensitive data and resources to unauthorized access. IAM roles provide a secure mechanism for granting EC2 instances access to AWS services. Without a properly configured IAM role, instances may rely on less secure methods like hardcoded credentials, increasing the risk of compromised access keys and subsequent data breaches. Attackers could exploit this lack of role-based access control to gain unauthorized access to the instance and its associated resources. The impact of this misconfiguration could be severe, ranging from data exfiltration and unauthorized modification of resources to complete system compromise. Implementing IAM roles ensures that instances only have the necessary permissions, adhering to the principle of least privilege and reducing the potential impact of a compromise. To mitigate this, ensure each EC2 instance has a dedicated IAM role attached. Regularly review and update these roles to maintain the principle of least privilege. Restrict permissions granted to the role to only those strictly required for the instance's functionality. Monitor access logs for suspicious activity.

## Remediation

Manual steps: EC2 Instance - Manual remediation steps: The most common setup is the AWS default that allows for EC2 access to AWS Services. For most, this is a great way to realize flexible, yet secure, EC2 access enabled for your instances. Select this when you launch EC2 instances to automatically inherit these permissions. IAM Go to the AWS console IAM dashboard. In the navigation pane, choose Roles, Create new role. Under 'Choose the service that will use this role' select EC2, then 'Next:Permissions.' On the Attach permissions policies page, select an AWS managed policy that grants your instance access to the resources that they need, then 'Next:Tags.' Add tags (optional), the select 'Next:Review.' On the Create role and Review page, type a name for the role and choose Create role. EC2 Go to the AWS console EC2 dashboard. Select Running Instances. Check the instance you want to modify. From the Actions pull down menu, select Modify IAM role under Security. On the Modify IAM role page, under the IAM role pull down menu, choose the role created in the IAM steps above.
