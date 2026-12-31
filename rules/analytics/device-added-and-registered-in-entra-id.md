# Device Added and Registered in Entra ID
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account: Cloud Account (T1136.003)
ReqData: Azure Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/device-added-and-registered-in-entra-id

## Description

A device registration observed in Entra ID. The device might be registered by actors to establish persistence or access resources protected by device-based policies.

## Attacker's goals

Establish persistence in the tenant by registering an attacker-controlled device.

## Investigative actions

Verify whether the added and registered device is expected. Verify whether the identity should be adding and registering devices in Azure Active Directory.

## Variations (fields that differ from the rule above)

### Device Matching a Known Phishing Kit Pattern Added and Registered in Entra ID
Sev: Medium

**Description:**
A device matching a registration pattern associated with a phishing-as-a-service kit was added and registered in Entra ID, possibly to persist with a stolen token.

### Device with RoadTools Default Name Added and Registered in Entra ID
Sev: Medium

**Description:**
A device with a name matching a pattern commonly used by attack tools was added and registered in Entra ID. The device display name resembles an auto-generated naming convention that deviates from the standard Windows default.

### Device with New OS Version Added and Registered in Entra ID from a New Datacenter ASN
Sev: Low

**Description:**
A device was added and registered in Entra ID with an OS version and from an ASN never seen in device registrations in the organization, using a datacenter IP address.

### Device Added and Registered in Entra ID from a New ASN via a Remote Desktop Tunnel IP
Sev: Low

**Description:**
A device was added and registered in Entra ID from an IP address associated with remote desktop tunneling, using an ASN never seen in device registrations in the organization.
