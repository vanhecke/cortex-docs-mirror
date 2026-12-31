# AWS Macie is not enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_MACIE_SESSION
Clouds: AWS
FID: 60000881
FType: AWS Macie is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-macie-is-not-enabled

## Description

The absence of an enabled Macie service leaves sensitive data within object storage unprotected, significantly increasing the risk of undetected data exfiltration and compliance failures across an environment. Macie is a critical data security service designed to discover, classify, and protect sensitive information stored in object storage. When Macie is not enabled, sensitive data such as personally identifiable information (PII) or intellectual property can remain undiscovered and unmonitored. This misconfiguration could lead to an attacker easily identifying and exfiltrating valuable data without triggering any automated alerts or detection mechanisms. The misconfiguration of an inactive Macie instance can result in severe data breaches, significant financial penalties from regulatory non-compliance, and severe reputational damage. Enabling Macie provides continuous automated monitoring and classification of sensitive data, which is essential for maintaining a strong security posture and adhering to various data protection regulations. Proactive data discovery minimizes the window of opportunity for attackers. To mitigate this risk, ensure Macie is enabled and configured for all relevant object storage buckets across all regions where sensitive data might reside. Regularly review Macie findings and integrate them into existing security incident response workflows. This practice ensures continuous protection and automated detection capabilities for sensitive data assets, significantly enhancing overall data security.

## Remediation

To enable Macie in the specific region, Log in to your AWS Management Console. By using the AWS Region selector in the upper-right corner of the page, select the Region which is reported. In the AWS Management Console, search for "Macie" in the services search bar or locate it under the "Security, Identity, & Compliance" category. On the Amazon Macie page, choose Get started. Choose Enable Macie. To re-enable macie after suspended in the region, Log in to your AWS Management Console. By using the AWS Region selector in the upper-right corner of the page, select the Region which is reported. In the AWS Management Console, search for "Macie" in the services search bar or locate it under the "Security, Identity, & Compliance" category. In the Macie dashboard, navigate to the 'settings' section. Click on the 'Re-enable Macie' button under the 'Suspend Macie' section. After enabling Macie, you can further configure policies, alerts, and other settings according to your organization's security and compliance needs.
