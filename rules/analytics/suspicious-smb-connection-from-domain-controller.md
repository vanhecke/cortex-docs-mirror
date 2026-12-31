# Suspicious SMB connection from domain controller
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material: Pass the Hash (T1550.002)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/suspicious-smb-connection-from-domain-controller

## Description

A domain controller has initiated an SMB connection to another host. The domain controllers usually communicate over SMB only with other domain controllers. An attacker can abuse such sessions for relay attacks.

## Attacker's goals

An attacker is attempting to steal credentials and move laterally within a network.

## Investigative actions

Check if the destination is domain controller, if it is, exclude it. Look for earlier connections to the DC, which may cause it to initiate the session.
