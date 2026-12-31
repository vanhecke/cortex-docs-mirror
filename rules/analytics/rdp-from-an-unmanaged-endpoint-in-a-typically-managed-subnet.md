# RDP from an unmanaged endpoint in a typically managed subnet
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rdp-from-an-unmanaged-endpoint-in-a-typically-managed-subnet

## Description

An RDP connection was established from an unmanaged endpoint in a typically managed subnet, indicating a possible lateral movement.

## Attacker's goals

Lateral movement to critical assets from an unmanaged host.

## Investigative actions

Verify if the source endpoint is authorized to perform RDP connections. Validate that the source endpoint is managed or unmanaged. Investigate the user account used for the RDP connection.

## Variations (fields that differ from the rule above)

### RDP from an unmanaged endpoint in a typically managed subnet with a significantly higher number of managed endpoints in the subnet

**Description:**
An RDP connection was established from an unmanaged endpoint in a typically managed subnet, indicating a possible lateral movement. The source subnet has a significantly higher number of managed endpoints compared to the unmanaged ones.
