# ECR image scan on push is not enabled misconfiguration detected in code

ID: appsec/appsec_aws_163
Severity: High
Tags: cortex-cloud, appsec

Amazon ECR is a fully managed container registry used to store, manage and deploy container images. ECR Image Scanning assesses and identifies operating system vulnerabilities. Using automated image scans you can ensure container image vulnerabilities are found before getting pushed to production. ECR APIs notify if vulnerabilities were found when a scan completes.

## Response

Resource: AWS::ECR::Repository Arguments: Properties.ImageScanningConfiguration.ScanOnPush - (Required) Indicates whether images are scanned after being pushed to the repository (true) or not scanned (false). Resources: ImageScanTrue: Type: AWS::ECR::Repository Properties: ... + ImageScanningConfiguration: + ScanOnPush: true
