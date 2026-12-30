# An IPv6 duplicate address is detected on the WAN uplinks

ID: posture/finding-rules-an-ipv6-duplicate-address-is-detected-on-the-wan-uplinks
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This alert will be triggered if the security appliance detects that two devices use the same IPv6 address on the WAN uplinks. IP conflicts generally result in connectivity issues for both devices. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'An IPv6 duplicate address is detected on the WAN uplinks' checkbox. Click on 'Save' button.
