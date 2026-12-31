# Rare connection to external IP address or host by an application using RMI-IIOP or LDAP protocol
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: Palo Alto Networks Url Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-connection-to-external-ip-address-or-host-by-an-application-using-rmi-iiop-or-ldap-protocol

## Description

A process made a connection to an external IP address or host that is rarely connected to by the organization.

## Attacker's goals

Connect to a server to retrieve commands or exfiltrate data.

## Investigative actions

Check whether the process was injected or otherwise subverted for malicious use.

## Variations (fields that differ from the rule above)

### Rare connection to external IP address or host by a java application using LDAP protocol
Sev: Medium

**Description:**
A Java Process that never created LDAP connection before connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

### Rare connection to external IP address or host by a java application using LDAP protocol
Sev: Medium

**Description:**
A Java Process that never created RMI-IIOP connection before connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

### Rare connection to external IP address or host by a java application using LDAP protocol
Sev: Low

**Description:**
A Java Process connected to an external IP address or host, which is rarely connected to from the organization using LDAP protocol.

### Rare connection to external IP address or host by a java application using RMI-IIOP protocol
Sev: Low

**Description:**
A Java Process connected to an external IP address or host, which is rarely connected to from the organization using RMI-IIOP protocol.
