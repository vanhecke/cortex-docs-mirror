# AWS Amazon Machine Image (AMI) is publicly accessible

ID: posture/detection-rules-aws-amazon-machine-image-ami-is-publicly-accessible
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Amazon Machine Images (AMIs) pose a significant security risk. An attacker could potentially download and analyze these AMIs, revealing sensitive information or exploiting misconfigurations within the image to gain unauthorized access to systems. Amazon Machine Images are used to launch instances. If an AMI's permissions are not properly configured to restrict access to only authorized users within your organization, an attacker could easily launch instances based on this image, potentially compromising your cloud environment. This could lead to data breaches, unauthorized resource consumption, or further lateral movement within your infrastructure. The impact of this misconfiguration could be severe, resulting in data loss, financial losses due to unauthorized resource usage, and reputational damage. Restricting access to AMIs ensures only authorized users can launch instances based on them, limiting the potential impact of a compromised AMI. To mitigate this risk, ensure all AMIs are configured with appropriate access controls. Restrict access to authorized accounts and users only. Regularly review and update AMI permissions to reflect current security policies. Employ strong access management practices, such as the principle of least privilege.

## Response

Manual steps: EC2 Image - Manual remediation steps: Login to the AWS Console and navigate to 'EC2' service. In the navigation pane, choose AMIs. Select your AMI from the list, and then choose Actions, Modify Image Permissions. Choose Private and choose Save.
