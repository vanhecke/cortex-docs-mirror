# Performance Monitoring ACL

ID: posture/finding-rules-performance-monitoring-acl
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls stats.do, threads.do, and replication.do access from an unauthenticated connection. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'If it is set to true, only admin user or user from allowed ip address can access stats.do, threads.do and replication.do' check box. Click the 'Save' button at the bottom of the section.
