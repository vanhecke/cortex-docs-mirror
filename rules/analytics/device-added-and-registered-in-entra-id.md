# Device Added and Registered in Entra ID

ID: analytics/device-added-and-registered-in-entra-id
Severity: Informational
Type: analytics
MITRE: Create Account: Cloud Account (T1136.003)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A device registration observed in Entra ID. The device might be registered by actors to establish persistence or access resources protected by device-based policies.

## Goal

Establish persistence in the tenant by registering an attacker-controlled device.

## Response

Verify whether the added and registered device is expected. Verify whether the identity should be adding and registering devices in Azure Active Directory.

## Variation 1: Device Matching a Known Phishing Kit Pattern Added and Registered in Entra ID

Name: Device Matching a Known Phishing Kit Pattern Added and Registered in Entra ID
Severity: Medium
Description: A device matching a registration pattern associated with a phishing-as-a-service kit was added and registered in Entra ID, possibly to persist with a stolen token.

## Variation 2: Device with RoadTools Default Name Added and Registered in Entra ID

Name: Device with RoadTools Default Name Added and Registered in Entra ID
Severity: Medium
Description: A device with a name matching a pattern commonly used by attack tools was added and registered in Entra ID. The device display name resembles an auto-generated naming convention that deviates from the standard Windows default.

## Variation 3: Device with New OS Version Added and Registered in Entra ID from a New Datacenter ASN

Name: Device with New OS Version Added and Registered in Entra ID from a New Datacenter ASN
Severity: Low
Description: A device was added and registered in Entra ID with an OS version and from an ASN never seen in device registrations in the organization, using a datacenter IP address.

## Variation 4: Device Added and Registered in Entra ID from a New ASN via a Remote Desktop Tunnel IP

Name: Device Added and Registered in Entra ID from a New ASN via a Remote Desktop Tunnel IP
Severity: Low
Description: A device was added and registered in Entra ID from an IP address associated with remote desktop tunneling, using an ASN never seen in device registrations in the organization.
