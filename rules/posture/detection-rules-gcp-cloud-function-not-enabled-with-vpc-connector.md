# GCP Cloud Function not enabled with VPC connector

ID: posture/detection-rules-gcp-cloud-function-not-enabled-with-vpc-connector
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Cloud Function lacking VPC Connector exposes them to unauthorized network access. This increases the risk of data breaches and compromises sensitive information. GCP Cloud Functions, without a VPC connector, can access resources outside their intended network perimeter. This exposes the function to untrusted IPs and potential attacks. Without a secure connection, data exfiltration becomes easier, potentially leading to significant data loss or regulatory non-compliance. The impact of this misconfiguration includes unauthorized access to internal resources, data breaches, and potential service disruptions. Implementing a VPC connector ensures that Cloud Functions only communicate with authorized resources within the Virtual Private Cloud (VPC), reducing the attack surface and mitigating security risks. Best practices involve configuring a VPC connector for each Cloud Function, restricting network access to only necessary resources. Employ Cloud NAT for external access needs. Regularly review and update network configurations to maintain a secure environment and prevent unauthorized access.

## Response

Login to GCP console Navigate to 'Cloud Functions' service (Left Panel) Click on the alerting function Click on 'EDIT' Click on 'Runtime, build, connections and security settings’ drop-down to get the detailed view Click on the 'CONNECTIONS' tab Under Section 'Egress settings', select a VPC connector from the dropdown In case VPC connector is not available, select 'Custom' and Click on 'Create a Serverless VPC Connector', follow the link to create a Serverless VPC connector: https://cloud.google.com/vpc/docs/configure-serverless-vpc-access Once the Serverless VPC connector is available, select it from the dropdown Click on 'NEXT' Click on 'DEPLOY'
