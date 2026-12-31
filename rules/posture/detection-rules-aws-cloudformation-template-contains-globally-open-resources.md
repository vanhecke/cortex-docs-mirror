# AWS CloudFormation template contains globally open resources
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFORMATION_STACK
Clouds: AWS
FID: 60000249
FType: AWS CloudFormation template contains globally open resources
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudformation-template-contains-globally-open-resources

## Description

Unsecured AWS CloudFormation templates, when deployed, create resources with globally open network access, exposing the environment to unauthorized access. This exposes the underlying infrastructure to attacks from untrusted IPs. CloudFormation templates define infrastructure resources. Using globally open security groups or network access control lists ('0.0.0.0/0', '::/0') within these templates allows any IP address to access the resources. This misconfiguration bypasses intended security controls, enabling attackers to potentially exploit exposed services or compromise sensitive data. The impact of this misconfiguration is significant, ranging from data breaches and unauthorized resource access to complete system compromise. Restricting network access to only trusted IP addresses minimizes the attack surface, enhancing overall security posture and reducing the risk of successful exploitation. To mitigate this, thoroughly review all CloudFormation templates before deployment. Restrict security group and network ACL rules to explicitly defined, trusted IP addresses or ranges.

## Remediation

Prisma Cloud encourages you to review the template and ensure this is the intended behavior. Goto the AWS CloudFormation dashboard. Click on the Stack you want to modify. Select the Template tab and then View in Designer. Make your template modifications. Check for syntax errors in your template by choosing Validate template near the top of the page. Select Save from the file (icon) menu. Choose Amazon S3 bucket, name your template and Save. Copy the bucket URL and click OK. Select Close to close Designer. Click on the Stack you want to modify. From the Actions pull down menu, select Update stack Choose Replace current template and paste the URL from Designer into the Amazon S3 URL field. Then click on Next. Specify stack details, then click on Next. Configure stack options, then click on Next. Review, then select Update stack near the bottom of the page.
