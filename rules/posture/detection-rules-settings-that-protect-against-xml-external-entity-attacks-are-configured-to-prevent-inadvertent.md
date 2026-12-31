# Settings that protect against XML External Entity attacks are configured to prevent inadvertent disclosure of confidential data
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/settings-that-protect-against-xml-external-entity-attacks-are-configured-to-prevent-inadvertent

## Description

In XML External Entity (XXE) attack, an attacker is able to access local or remote app data in vulnerable XML-apps, potentially allowing access to confidential data, denial of service, server side request forgery, or port scanning within the app parser. Make sure you enable settings that prevent XXE attacks within your apps.

## Remediation

ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : XMLdoc2 entity validation with whitelist, Please follow steps below to remediate violation for : Disable Entity Expansion, Please follow steps below to remediate violation for : Setting Entity Expansion Threshold, Please follow steps below to remediate violation for : XML External Entity Processing - Whitelist, Please follow steps below to remediate violation for : XMLdoc/XMLUtil entity validation with whitelist, Please follow steps below to remediate violation for : Escape XML Response
