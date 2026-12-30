# Ensure that devices connecting have AV and a local firewall enabled

ID: posture/finding-rules-ensure-that-devices-connecting-have-av-and-a-local-firewall-enabled
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require that all devices connecting to the network have antivirus software and a local firewall enabled to prevent malware and unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To ensure that devices connecting have AV and a local firewall enabled, use the Microsoft Intune admin center: Select Endpoint Manager under Admin Centers. Select Devices, then under Policy select Compliance Policies. If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate machine (PC/MAC) Platform. Click on the policy name. Under Configuration settings click Edit. Under Device Security set the values for Firewall, Antivirus, and Antispyware all to Require (Depending on the platform chosen, some configurations may be hidden). If the are existing policies, per each policy - Click on the policy name. Under Configuration settings click Edit. Under Device Security set the values for Firewall, Antivirus, and Antispyware all to Require (Depending on the platform chosen, some configurations may be hidden).
