# AWS Elastic Beanstalk environment managed platform updates are not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_ELASTIC_BEANSTALK_ENVIRONMENT
Clouds: AWS
FID: 60001452
FType: AWS Elastic Beanstalk environment managed platform updates are not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-beanstalk-environment-managed-platform-updates-are-not-enabled

## Description

AWS Elastic Beanstalk environments without managed platform updates enabled present a significant security risk. Disabling automatic updates leaves applications vulnerable to known exploits and unpatched security flaws. Elastic Beanstalk's managed platform updates automatically install critical security patches and performance improvements. Failure to enable this feature exposes applications to various attacks, including those exploiting outdated software versions or known vulnerabilities. Attackers could potentially gain unauthorized access, leading to data breaches or service disruptions. The impact of this misconfiguration could be severe, ranging from application downtime and performance degradation to full-scale compromise and data loss. Enabling automatic updates ensures environments benefit from the latest security patches and features, minimizing the attack surface and improving overall resilience. To mitigate this risk, enable managed platform updates for all Elastic Beanstalk environments. Regularly review and update the platform versions to leverage the latest security enhancements. Monitor for any unexpected update failures and investigate promptly.

## Remediation

To configure managed platform updates for Elastic Beanstalk environment, perform the following actions Sign in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to 'Elastic Beanstalk' service In the navigation pane, choose 'Environments', then select the reported environment's name from the list In the navigation pane, choose Configuration In the 'Updates, monitoring, and logging' configuration category, choose Edit Under 'Managed platform updates' section, Enable Managed updates by selecting the 'Activated' checkbox If managed updates are enabled, select a maintenance window, and then select an 'Update level' according to your business requirements To save the changes choose 'Apply' at the bottom of the page
