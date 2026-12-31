# AWS EBS snapshots are accessible to public
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EBS_SNAPSHOT
Clouds: AWS
FID: 60000030
FType: AWS EBS snapshots are accessible to public
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ebs-snapshots-are-accessible-to-public

## Description

Publicly accessible Amazon EBS snapshots expose sensitive data to unauthorized users. This misconfiguration allows anyone to download and potentially exploit the data within these snapshots. Amazon EBS snapshots are persistent block storage volumes used with Amazon EC2 instances. Making snapshots public removes access controls, enabling any individual with internet access to download the snapshot and potentially access sensitive data stored within. This exposes the organization to data breaches and unauthorized data exfiltration. The impact of this misconfiguration includes data loss, unauthorized access to sensitive information, and potential regulatory fines for non-compliance. Restricting access to only authorized users protects sensitive data and maintains compliance. Best practices ensure that only those with a legitimate need can access the data, minimizing the risk of breaches. To mitigate this risk, ensure that all EBS snapshots have appropriate access controls. Restrict access to specific AWS accounts or IAM roles. Regularly review snapshot permissions and remove unnecessary public access.

## Remediation

Manual steps: EBS Snapshot - This remediation address the Amazon Elastic Block Store (EBS) snapshots that are accessible to the public. This means that anyone with access to the AWS console could potentially access and download these snapshots, potentially exposing sensitive data: Log in to the AWS console: Access the AWS Management Console using your AWS account credentials. Select the specific region: From the region dropdown menu in the top right corner of the console, choose the region where the affected EBS snapshots are located. This region is specified in the alert you received. Navigate to the EC2 service: In the AWS console, search for and select the 'EC2' service. Access the Snapshots: Under the 'Elastic Block Storage' section, click on the 'Snapshots' option. Identify the affected snapshots: Locate the specific snapshots that are flagged as publicly accessible. These snapshots will be listed in the 'Snapshots' view. Change snapshot permissions: For each affected snapshot, click on its Snapshot ID to access its details. In the snapshot details page, locate the 'Share permissions' section. Under 'Snapshot settings' and click on 'Modify permissions', change the value of the 'Sharing options' field to 'Private' and Click on the 'Modify Permissions'. This will restrict access to the snapshot to only authorized users within your AWS account. Note: Carefully review and test these steps before implementing them in your production environment. Changing snapshot permissions can impact the availability of your EC2 instances if they rely on these snapshots for data recovery or other purposes. Ensure you have a backup plan in place before making any changes. CLI code: EBS Snapshot - This command removes the 'all' group from the 'createVolumePermission' attribute of the specified snapshot, making it inaccessible to the public: aws ec2 modify-snapshot-attribute --snapshot-id ${entity} --attribute createVolumePermission --operation-type remove --group-names all --region ${entity}
