# AWS ECR Repository not configured with a lifecycle policy
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_IMAGE_REPOSITORY
Clouds: AWS
FID: 60000695
FType: AWS ECR Repository not configured with a lifecycle policy
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecr-repository-not-configured-with-a-lifecycle-policy

## Description

ECR repositories lacking lifecycle policies risk accumulating outdated and unused images, increasing storage costs and potential security vulnerabilities. Amazon Elastic Container Registry (ECR) lifecycle policies automate the management of container images, including deletion of old or unused images based on age or count. Without a lifecycle policy, repositories can grow uncontrollably, leading to increased storage costs. Furthermore, outdated images may contain known vulnerabilities, increasing the risk of successful exploits. The impact of this misconfiguration includes excessive storage costs, potential security risks from using outdated images with known vulnerabilities, and performance degradation due to searching through a large number of images. Implementing a lifecycle policy is crucial for maintaining a secure and efficient container image registry. To mitigate this, configure a lifecycle policy for each ECR repository. Define rules to automatically delete images based on age (e.g., delete images older than 30 days) or image count (e.g., keep only the 5 latest images). Regularly review and update the lifecycle policy to ensure it aligns with your organization's needs.

## Remediation

To configure AWS ECR Repository with a lifecycle policy follow the steps mentioned in below URL: https://docs.aws.amazon.com/AmazonECR/latest/userguide/lpp_creation.html
