# AWS CodeBuild project not configured with logging configuration

ID: posture/detection-rules-aws-codebuild-project-not-configured-with-logging-configuration
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS CodeBuild projects lacking logging configurations pose a significant security risk. These projects are vulnerable to unauthorized access and malicious activities, hindering incident response and investigation efforts. CodeBuild, a managed build service, requires proper logging for security monitoring and troubleshooting. Without logging, malicious code injection or unauthorized deployments go undetected, potentially leading to data breaches, system compromises, or deployment of harmful applications. Attackers could exploit this misconfiguration to execute arbitrary code within the build environment. The impact of this misconfiguration includes compromised build artifacts, data breaches, and disrupted application deployments. Comprehensive logs enable security teams to track activities, detect anomalies, and respond effectively to security incidents. Robust logging provides crucial audit trails and facilitates faster incident response. To mitigate this risk, configure detailed logging for all CodeBuild projects. Ensure logs capture all build-related events, including input and output data, environment variables, and execution times. Regularly review logs to identify suspicious activity and promptly address any detected anomalies.

## Response

Sign in to the AWS console. Navigate to the CodeBuild service In the left navigation pane, select 'Build Projects' under 'Build' Go to your AWS CodeBuild project Select the 'Project details' tab, and under the 'Logs' section, select 'Edit' Under the 'Edit Logs' page, based on the requirement, select either 'CloudWatch logs' or 'S3 logs' For CloudWatch logging, provide a log group name For S3 logging, provide the bucket name Click on 'Update logs'.
