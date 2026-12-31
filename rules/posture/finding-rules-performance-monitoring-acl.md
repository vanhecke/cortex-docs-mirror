# Performance Monitoring ACL
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001752
FType: Performance Monitoring ACL is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/performance-monitoring-acl

## Description

Controls stats.do, threads.do, and replication.do access from an unauthenticated connection. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'If it is set to true, only admin user or user from allowed ip address can access stats.do, threads.do and replication.do' check box. Click the 'Save' button at the bottom of the section.
