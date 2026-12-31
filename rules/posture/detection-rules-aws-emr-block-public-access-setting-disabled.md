# AWS EMR Block public access setting disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_BLOCK_PUBLIC_ACCESS
Clouds: AWS
FID: 60000599
FType: AWS EMR Block public access setting disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-block-public-access-setting-disabled

## Description

Disabling the AWS EMR block public access setting exposes Amazon EMR clusters to unauthorized access from the internet. This misconfiguration allows attackers to potentially compromise the cluster. The AWS EMR block public access setting controls whether EMR clusters can launch in public subnets with internet-accessible security groups. Disabling this setting means clusters can launch even if their security groups permit inbound internet traffic, bypassing intended security controls. This creates a significant attack surface, allowing malicious actors to gain unauthorized access to the cluster and its resources. The impact of this misconfiguration is unauthorized access to sensitive data processed by the EMR cluster, potential data breaches, and disruption of services. Enabling this setting ensures that only explicitly allowed inbound traffic is permitted, minimizing the risk of unauthorized access. It strengthens the security posture of EMR clusters. To remediate this misconfiguration, ensure the 'block public access' setting is enabled for all AWS EMR clusters in every AWS region. Regularly review and audit the security group configurations associated with your EMR clusters, ensuring only necessary inbound traffic is permitted. Proactively monitor for any changes to these settings.

## Remediation

Refer to the following URL to configure AWS EMR Block public access: https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-block-public-access.html
