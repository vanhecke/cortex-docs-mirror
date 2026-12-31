# Enable MID Audit Log
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001929
FType: MID Audit Log is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-mid-audit-log

## Description

The MID Server command audit log records details such as the command name, command hash, name of credential used and execution status. Once enabled, audit logs can be viewed users with the role agent_security_admin in the ecc_agent_command_audit_log table or by navigating to MID Server > Command Audit Logs. In the event of a security investigation, this table can be by incident response teams to audit the commands run on the MID server. Without this log there might not be sufficient details to respond to situations such as unauthorized account use. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'mid.log.command_audit.enable'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
