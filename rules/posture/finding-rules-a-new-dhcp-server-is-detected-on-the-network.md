# A new DHCP server is detected on the network

ID: posture/finding-rules-a-new-dhcp-server-is-detected-on-the-network
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if a DHCP offer, ACK, or NACK message from a new MAC address (not seen in the last month) is observed by the switch. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A new DHCP server is detected on the network' checkbox. Click on 'Save' button.
