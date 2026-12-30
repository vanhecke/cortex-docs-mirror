# AWS Automation and Collection

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Cortex AgentiX Data Sources and Connectors > Vendor-specific data sources and connectors > Amazon > AWS Automation and Collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/amazon/aws-automation-and-collection
Products: cortex-agentix
Summary: Use Amazon data for Cortex AgentiX.
> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace.md).

Integrate with Amazon Web Services (AWS) to automate and orchestrate security operations across AWS services. This connector runs automation and remediation commands, fetches issues, ingests threat intelligence indicators, and retrieves secrets across services such as EC2, IAM, GuardDuty, Security Hub, S3, Lambda, CloudTrail, CloudWatch Logs, Organizations, WAF, EKS, DynamoDB, and Secrets Manager.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [Amazon DynamoDB](https://xsoar.pan.dev/docs/reference/integrations/amazon-dynamo-db): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - AccessAnalyzer](https://xsoar.pan.dev/docs/reference/integrations/aws---access-analyzer): Amazon Web Services IAM Access Analyzer. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - ACM](https://xsoar.pan.dev/docs/reference/integrations/aws---acm): Amazon Web Services Certificate Manager Service (ACM). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - Athena - Beta](https://xsoar.pan.dev/docs/reference/integrations/aws---athena---beta): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - CloudTrail](https://xsoar.pan.dev/docs/reference/integrations/aws---cloud-trail): Amazon Web Services CloudTrail. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - CloudWatchLogs](https://xsoar.pan.dev/docs/reference/integrations/aws---cloud-watch-logs): Amazon Web Services CloudWatch Logs (logs). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - EC2](https://xsoar.pan.dev/docs/reference/integrations/aws---ec2): Amazon Web Services Elastic Compute Cloud (EC2). This connector is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, or Cortex AgentiX license.
* [AWS - GuardDuty](https://xsoar.pan.dev/docs/reference/integrations/aws---guard-duty): Amazon Web Services Guard Duty Service (gd). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - IAM](https://xsoar.pan.dev/docs/reference/integrations/aws---iam): Amazon Web Services Identity and Access Management (IAM). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [AWS - IAM Identity Center](https://xsoar.pan.dev/docs/reference/integrations/aws---iam-identity-center): Amazon Web Services IAM Identity Center. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - Lambda](https://xsoar.pan.dev/docs/reference/integrations/aws---lambda): Amazon Web Services Serverless Compute service (lambda). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - Organizations](https://xsoar.pan.dev/docs/reference/integrations/aws---organizations): Manage Amazon Web Services accounts and their resources. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - Route53](https://xsoar.pan.dev/docs/reference/integrations/aws---route53): Amazon Web Services Managed Cloud DNS Service. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - S3](https://xsoar.pan.dev/docs/reference/integrations/aws---s3): Amazon Web Services Simple Storage Service (S3). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - Security Hub](https://xsoar.pan.dev/docs/reference/integrations/aws---security-hub): Amazon Web Services Security Hub Service. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - SNS](https://xsoar.pan.dev/docs/reference/integrations/aws---sns): Amazon Web Services Simple Notification Service (SNS). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - SQS](https://xsoar.pan.dev/docs/reference/integrations/aws---sqs): Amazon Web Services Simple Queuing Service. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS - System Manager](https://xsoar.pan.dev/docs/reference/integrations/aws---system-manager): AWS Systems Manager is the operations hub for your AWS applications and resources and a secure end-to-end management solution for hybrid cloud environments that enables safe and secure operations at scale. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS Feed](https://xsoar.pan.dev/docs/reference/integrations/aws-feed): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS Network Firewall](https://xsoar.pan.dev/docs/reference/integrations/aws-network-firewall): AWS Network Firewall is a stateful, managed network firewall and intrusion detection and prevention service for Amazon Virtual Private Cloud (Amazon VPC). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS Sagemaker](https://xsoar.pan.dev/docs/reference/integrations/aws-sagemaker): AWS Sagemaker - Demisto Phishing Email Classifier. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS Security Lake](https://xsoar.pan.dev/docs/reference/integrations/aws-security-lake): Amazon Security Lake is a fully managed security data lake service. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS-EKS](https://xsoar.pan.dev/docs/reference/integrations/aws-eks): The AWS EKS integration allows for the management and operation of Amazon Elastic Kubernetes Service (EKS) clusters. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS-ILM](https://xsoar.pan.dev/docs/reference/integrations/aws-ilm): Integrate with AWS's services to execute CRUD and Group operations for employee lifecycle processes. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AwsSecretsManager](https://xsoar.pan.dev/docs/reference/integrations/aws-secrets-manager): AWS Secrets Manager helps you to securely encrypt, store, and retrieve credentials for your databases and other services. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS-SNS-Listener](https://xsoar.pan.dev/docs/reference/integrations/aws-sns-listener): Amazon Simple Notification Service (SNS) is a managed service that provides message delivery from publishers to subscribers. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AWS-WAF](https://xsoar.pan.dev/docs/reference/integrations/aws-waf): Amazon Web Services Web Application Firewall (WAF). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

To configure this connector, follow the steps outlined in the configuration wizard.
