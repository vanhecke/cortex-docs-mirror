# Uncommon service stop operation

ID: analytics/uncommon-service-stop-operation
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489)
Tactics: Impact (TA0040)
Data sources: XDR Agent

An attempt to stop a service was made using an unusual shell command.

## Goal

Attackers may disable services to disrupt system functionality and weaken security defenses.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
