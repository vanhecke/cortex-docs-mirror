# AWS Default Security Group does not restrict all traffic
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SECURITY_GROUP
Clouds: AWS
FID: 60000022
FType: AWS Default Security Group does not restrict all traffic
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-default-security-group-does-not-restrict-all-traffic

## Description

Default AWS security groups permitting unrestricted inbound and outbound traffic pose a significant security risk. Unrestricted access allows unauthorized network connections, potentially leading to data breaches and system compromises. The default security group's permissive configuration, allowing all outbound and denying all inbound traffic by default, creates a misconfiguration. Without explicit rules, attackers could potentially exploit this to gain unauthorized access to instances associated with the default security group. Outbound traffic, while seemingly less risky, can facilitate data exfiltration or command-and-control communication for malicious actors. The impact of this misconfiguration could be severe, ranging from unauthorized data access and modification to complete system takeover. Restricting traffic through security groups is crucial for implementing the principle of least privilege and limiting the potential attack surface. This best practice ensures only necessary traffic is allowed, minimizing the impact of any potential compromise. To mitigate this risk, remove all inbound and outbound rules from default security groups. Never attach the default security group to any instances or resources. Instead, create separate, custom security groups with explicitly defined rules for inbound and outbound traffic, allowing only necessary connections. Regularly review and update security group rules to maintain a secure configuration.

## Remediation

Manual steps: EC2 Security Group - Manual remediation steps: Before making any changes, please check the impact on your applications/services. For Resources associated with the alerted security group: Identify AWS resources that exist within the default security group Create a set of least privilege security groups for those resources Place the resources in those security groups Remove the associated resources from the default security group For alerted Security Groups: Log in to the AWS console In the console, select the specific region from the 'Region' drop-down on the top right corner, for which the alert is generated Navigate to the 'VPC' service For each region, Click on 'Security Groups' specific to the alert On section 'Inbound rules', Click on 'Edit Inbound Rules' and remove the existing rule, click on 'Save' On section 'Outbound rules', Click on 'Edit Outbound Rules' and remove the existing rule, click on 'Save'
