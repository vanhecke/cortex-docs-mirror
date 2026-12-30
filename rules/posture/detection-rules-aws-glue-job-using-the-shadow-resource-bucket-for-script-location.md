# AWS Glue Job using the shadow resource bucket for script location

ID: posture/detection-rules-aws-glue-job-using-the-shadow-resource-bucket-for-script-location
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Glue jobs utilizing an unintended S3 bucket for script storage present a significant security risk. AWS Glue, a serverless ETL service, allows users to specify an S3 bucket to store job scripts. Improper configuration, such as using a shadow resource bucket (an unauthorized bucket mimicking a legitimate one), exposes the job to unauthorized access and manipulation. An attacker could create a similarly named bucket beforehand, redirecting script storage and potentially injecting malicious code, leading to remote code execution. Successful exploitation of this misconfiguration grants attackers complete control over the Glue job, enabling data exfiltration, modification, or deletion. Maintaining control over script storage locations ensures data integrity and prevents unauthorized code execution. Using a known and trusted S3 bucket for script storage is crucial. To mitigate this risk, explicitly define the intended S3 bucket for each Glue job. Verify bucket ownership and enforce restrictions on the bucket's access policies. Regularly audit Glue job configurations and monitor for any unexpected bucket usage. Employ least privilege principles, granting only necessary permissions to the Glue service.

## Response

Manual steps: AWS Glue Job - Manual remediation steps: To update the script location for an AWS Glue Job: Sign in to the AWS Management Console and open the AWS Glue Studio console at https://console.aws.amazon.com/gluestudio/. In the navigation pane, choose 'ETL jobs'. Select the desired AWS Glue Job and choose 'Edit Job' from the 'Actions' drop-down. In the 'Job Details' window, under 'Advanced properties', verify that the 'Script path' and 'Script filename' are authorized and managed according to your business requirements. Move the required script to a new S3 bucket as per your requirements. In the AWS Glue Studio console, go to the 'Job details' tab and update the 'Script filename' and 'Script path' parameters to reflect the new S3 location. Choose 'Save'.
