# AWS SNS topic is exposed to unauthorized access

ID: posture/detection-rules-aws-sns-topic-is-exposed-to-unauthorized-access
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Simple Notification Service (SNS) topics with access allow unauthorized entities to subscribe and receive sensitive messages. This exposes sensitive data to attackers and compromises data confidentiality and integrity. Amazon SNS topics are configured with access control lists (ACLs). Improperly configured policies, specifically allowing unauthorized access, enable any actor to subscribe to the topic and receive notifications. Attackers can leverage this to gain unauthorized access to sensitive data sent via SNS, potentially leading to data breaches and business disruption. The impact of this misconfiguration is data exposure, leading to potential regulatory fines, reputational damage, and loss of customer trust. Restricting access to authorized entities only ensures only intended recipients receive notifications, thereby maintaining data confidentiality and preventing unauthorized access. Implement strong access controls by using IAM roles and policies to grant access only to authorized users and services. Regularly review and audit SNS topic configurations to identify and remediate any misconfigurations that grant excessive permissions.

## Response

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the 'Simple Notification Service' dashboard Go to 'Topics', from the left panel Select the reported SNS topic Click on the 'Edit' button from the top options bar On the edit page go to the 'Access Policy - optional' section Add the restrictive 'Condition' statement to the JSON editor to specify who can access the topic. OR Make 'Principal' restrictive so that only limited resources allowed. Click on 'Save changes'
