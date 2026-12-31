# GCP Cloud Function not enabled with VPC connector
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60000634
FType: GCP Cloud Function not enabled with VPC connector
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-function-not-enabled-with-vpc-connector

## Description

GCP Cloud Function lacking VPC Connector exposes them to unauthorized network access. This increases the risk of data breaches and compromises sensitive information. GCP Cloud Functions, without a VPC connector, can access resources outside their intended network perimeter. This exposes the function to untrusted IPs and potential attacks. Without a secure connection, data exfiltration becomes easier, potentially leading to significant data loss or regulatory non-compliance. The impact of this misconfiguration includes unauthorized access to internal resources, data breaches, and potential service disruptions. Implementing a VPC connector ensures that Cloud Functions only communicate with authorized resources within the Virtual Private Cloud (VPC), reducing the attack surface and mitigating security risks. Best practices involve configuring a VPC connector for each Cloud Function, restricting network access to only necessary resources. Employ Cloud NAT for external access needs. Regularly review and update network configurations to maintain a secure environment and prevent unauthorized access.

## Remediation

Login to GCP console Navigate to 'Cloud Functions' service (Left Panel) Click on the alerting function Click on 'EDIT' Click on 'Runtime, build, connections and security settings’ drop-down to get the detailed view Click on the 'CONNECTIONS' tab Under Section 'Egress settings', select a VPC connector from the dropdown In case VPC connector is not available, select 'Custom' and Click on 'Create a Serverless VPC Connector', follow the link to create a Serverless VPC connector: https://cloud.google.com/vpc/docs/configure-serverless-vpc-access Once the Serverless VPC connector is available, select it from the dropdown Click on 'NEXT' Click on 'DEPLOY'
