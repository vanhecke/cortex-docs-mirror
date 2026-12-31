# A service was disabled
Sev: Informational
Tactic: Impact (TA0040)
Tech: Service Stop (T1489)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-service-was-disabled

## Description

A service was disabled abnormally. This may be performed by malicious actors in an attempt to evade detection or limit functionality.

## Attacker's goals

Evade detection by certain programs. Limit the functionality and availability of systems, services, and network resources.

## Investigative actions

Check if the disabled service could potentially threaten a malicious actor, or if holds a critical role. Investigate the disabling process to understand if it performed other suspicious actions.

## Variations (fields that differ from the rule above)

### A service was disabled without using the ServiceControlManager RPC interface

**Description:**
A service was disabled abnormally through the registry. This may be performed by malicious actors in an attempt to evade detection or limit functionality.

### An injected process performed an uncommon service deactivation

### An unsigned process performed an uncommon service deactivation
Sev: Low
