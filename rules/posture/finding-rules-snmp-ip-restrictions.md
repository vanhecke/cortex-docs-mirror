# SNMP - IP restrictions

ID: posture/finding-rules-snmp-ip-restrictions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Use the appropriate dropdown menu to enable SNMP access for the Organization. This enables SNMP polling of the Organization through the Dashboard Cloud Controller. To enable SNMP polling directly to devices from a local NMS, you will need to go to Network-wide > General and enable SNMP access on a per-network basis. For more information about configuring SNMP. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Organization. Under Organization, click Configure, Then select Settings. Select a specific site on which the value need to be edited. Select suggested value for 'SNMP - IP restrictions' checkbox. Click on 'Save' button.
