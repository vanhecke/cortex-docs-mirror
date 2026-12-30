# Rare connection to external IP address or host by an application using RMI-IIOP or LDAP protocol

ID: analytics/rare-connection-to-external-ip-address-or-host-by-an-application-using-rmi-iiop-or-ldap-protocol
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Url Logs

A process made a connection to an external IP address or host that is rarely connected to by the organization.

## Goal

Connect to a server to retrieve commands or exfiltrate data.

## Response

Check whether the process was injected or otherwise subverted for malicious use.

## Variation 1: Rare connection to external IP address or host by a java application using LDAP protocol

Name: Rare connection to external IP address or host by a java application using LDAP protocol
Severity: Medium
Description: A Java Process that never created LDAP connection before connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

## Variation 2: Rare connection to external IP address or host by a java application using LDAP protocol

Name: Rare connection to external IP address or host by a java application using LDAP protocol
Severity: Medium
Description: A Java Process that never created RMI-IIOP connection before connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

## Variation 3: Rare connection to external IP address or host by a java application using LDAP protocol

Name: Rare connection to external IP address or host by a java application using LDAP protocol
Severity: Low
Description: A Java Process connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

## Variation 4: Rare connection to external IP address or host by a java application using RMI-IIOP protocol

Name: Rare connection to external IP address or host by a java application using RMI-IIOP protocol
Severity: Low
Description: A Java Process connected to an external IP address or host, which is rarely connected to from the organization using RMI-IIOP protocol.
