# Suspicious SMB connection from domain controller

ID: analytics/suspicious-smb-connection-from-domain-controller
Severity: Low
Type: analytics_bioc
MITRE: Use Alternate Authentication Material: Pass the Hash (T1550.002)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls

A domain controller has initiated an SMB connection to another host. The domain controllers usually communicate over SMB only with other domain controllers. An attacker can abuse such sessions for relay attacks.

## Goal

An attacker is attempting to steal credentials and move laterally within a network.

## Response

Check if the destination is domain controller, if it is, exclude it. Look for earlier connections to the DC, which may cause it to initiate the session.
