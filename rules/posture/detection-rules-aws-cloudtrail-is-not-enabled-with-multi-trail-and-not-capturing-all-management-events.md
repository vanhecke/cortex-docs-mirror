# AWS CloudTrail is not enabled with multi trail and not capturing all management events
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000003
FType: AWS CloudTrail is not enabled with multi trail and not capturing all management events
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-is-not-enabled-with-multi-trail-and-not-capturing-all-management-events

## Description

CloudTrail is not configured with multi-region support and fails to capture all management events, leading to a significant gap in audit logging. This misconfiguration prevents comprehensive visibility into critical administrative and API activity within the cloud environment. CloudTrail serves as the primary auditing service, logging all API calls and management events performed. Failure to enable a multi-region trail and capture all management events creates significant blind spots. An attacker could exploit this misconfiguration by performing unauthorized actions or escalating privileges in regions or services not being monitored, potentially going undetected and allowing a prolonged compromise of resources. This misconfiguration severely impacts an organization's ability to conduct thorough forensic investigations following a security incident. Without a complete record of management events, identifying the attack's origin, scope of compromise, or affected entities becomes exceptionally difficult. Implementing comprehensive CloudTrail logging across all regions is a fundamental best practice for maintaining a strong security posture, ensuring compliance, and facilitating effective incident detection and response. To mitigate this risk, it is imperative to configure CloudTrail to enable a multi-region trail that captures all management events across the entire environment. This ensures a centralized and comprehensive audit log for all activities. For environments utilizing organizational structures, implementing an organization trail can provide automatic logging for all associated accounts, streamlining management and ensuring consistent security coverage.

## Remediation

Refer to the following link to create/update the trail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html Refer to the following link for more info on logging management events: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html
