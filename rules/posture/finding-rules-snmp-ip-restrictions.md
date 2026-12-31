# SNMP - IP restrictions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000759
FType: SNMP - IP restrictions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/snmp-ip-restrictions

## Description

Use the appropriate dropdown menu to enable SNMP access for the Organization. This enables SNMP polling of the Organization through the Dashboard Cloud Controller. To enable SNMP polling directly to devices from a local NMS, you will need to go to Network-wide > General and enable SNMP access on a per-network basis. For more information about configuring SNMP. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Organization. Under Organization, click Configure, Then select Settings. Select a specific site on which the value need to be edited. Select suggested value for 'SNMP - IP restrictions' checkbox. Click on 'Save' button.
