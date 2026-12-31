# AWS SageMaker endpoint data encryption at rest not configured with CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SAGEMAKER_ENDPOINT_CONFIG
Clouds: AWS
FID: 60000736
FType: AWS SageMaker endpoint data encryption at rest not configured with CMK
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sagemaker-endpoint-data-encryption-at-rest-not-configured-with-cmk

## Description

SageMaker endpoints lacking data encryption at rest leave sensitive model data vulnerable to unauthorized access. This misconfiguration exposes confidential information stored on the underlying storage volume. SageMaker endpoint configuration allows specifying a Customer Managed Key (CMK) for data encryption at rest. Failure to configure this setting means SageMaker uses transient keys, offering weaker protection against data breaches. An attacker gaining access to the storage volume could steal sensitive model data or manipulate the model itself, leading to data compromise or model poisoning attacks. The impact of this misconfiguration is the potential exposure of sensitive model data and intellectual property. Using a CMK provides stronger encryption and centralized key management, reducing the risk of unauthorized access and data breaches. This aligns with best practices for data security and regulatory compliance. To mitigate this risk, explicitly configure a CMK for data encryption at rest for all SageMaker endpoints. Regularly review and audit endpoint configurations to ensure CMKs are properly set and managed.

## Remediation

To ensure that SageMaker endpoint configuration with data encryption using the KMS key, you must create a new EndpointConfig by cloning the existing endpoint configuration used by the endpoint and update it with the required changes. Sign in to the AWS Management Console. Go to the SageMaker service dashboard at https://console.aws.amazon.com/sagemaker/. In the navigation panel, under Inference, choose Endpoint configurations. Select the SageMaker endpoint that is reported, Click on clone on top right corner. Give a name to the Endpoint configuration and choose the Encryption key. For AWS Managed Keys, enter a KMS key ARN. For customer-managed keys, choose one from the drop-down. Click Create endpoint configuration. To update the endpoint using the endpoint configuration: Sign in to the AWS Management Console. Go to the SageMaker service dashboard at https://console.aws.amazon.com/sagemaker/. In the navigation panel, under Inference, choose Endpoints. Select the SageMaker endpoint that you want to examine, then click on it to access the resource configuration details under the "settings" tab. Scroll down to Endpoint Configuration Settings and click Change. choose to "use an existing endpoint configuration" and select the Endpoint configuration which is created earlier with encryption key specified. Click "Select endpoint configuration" and click "Update Endpoint" for changes to propagate.
