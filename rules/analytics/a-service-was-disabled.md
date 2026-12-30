# A service was disabled

ID: analytics/a-service-was-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489)
Tactics: Impact (TA0040)
Data sources: XDR Agent

A service was disabled abnormally. This may be performed by malicious actors in an attempt to evade detection or limit functionality.

## Goal

Evade detection by certain programs. Limit the functionality and availability of systems, services, and network resources.

## Response

Check if the disabled service could potentially threaten a malicious actor, or if holds a critical role. Investigate the disabling process to understand if it performed other suspicious actions.

## Variation 1: A service was disabled without using the ServiceControlManager RPC interface

Name: A service was disabled without using the ServiceControlManager RPC interface
Description: A service was disabled abnormally through the registry. This may be performed by malicious actors in an attempt to evade detection or limit functionality.

## Variation 2: An injected process performed an uncommon service deactivation

Name: An injected process performed an uncommon service deactivation

## Variation 3: An unsigned process performed an uncommon service deactivation

Name: An unsigned process performed an uncommon service deactivation
Severity: Low
