# Non-default permissions on MicrosoftDNS container

ID: posture/detection-rules-non-default-permissions-on-microsoftdns-container
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0006 (TA0006) (TA0006), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-default permissions on the MicrosoftDNS container, which stores all DNS zones and records. Unauthorized access can be abused to modify DNS records for interception or takeover attacks.

## Response

Remove non-default permissions from the MicrosoftDNS container. Only DnsAdmins, Domain Admins, and Enterprise Admins should have permissions on this container. Review ACEs using ADSI Edit and remove unauthorized entries.
