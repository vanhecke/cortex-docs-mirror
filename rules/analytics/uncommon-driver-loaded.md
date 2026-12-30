# Uncommon driver loaded

ID: analytics/uncommon-driver-loaded
Severity: Low
Type: analytics_bioc
MITRE: Rootkit (T1014)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit.

## Goal

Install a rootkit to gain kernel-level to gain full control over the machine or disable security products.

## Response

Investigate which process created the driver or how it has been loaded.

## Variation 1: Known malicious driver loaded

Name: Known malicious driver loaded
Severity: High
Description: Known malicious driver loaded.

## Variation 2: Uncommon driver loaded by a Web server process

Name: Uncommon driver loaded by a Web server process
Severity: High
Description: An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit by a Web server process.

## Variation 3: Uncommon and known vulnerable driver loaded

Name: Uncommon and known vulnerable driver loaded
Severity: Medium
Description: Uncommon and known vulnerable driver loaded.

## Variation 4: Globally rare and unsigned driver loaded from a non-standard path

Name: Globally rare and unsigned driver loaded from a non-standard path
Severity: High
Description: Globally rare and unsigned driver loaded from a non-standard path.

## Variation 5: Globally rare and unsigned driver loaded

Name: Globally rare and unsigned driver loaded
Severity: Medium
Description: Globally rare and unsigned driver loaded.

## Variation 6: Uncommon driver with a globally rare vendor loaded as a service

Name: Uncommon driver with a globally rare vendor loaded as a service
Severity: Medium

## Variation 7: Uncommon driver loaded from a non-standard path

Name: Uncommon driver loaded from a non-standard path
Severity: Medium
Description: An uncommon driver was loaded which may be an attempt to terminate the EDR or install rootkit from a non-standard path.

## Variation 8: Uncommon driver loaded with test signing mode enabled

Name: Uncommon driver loaded with test signing mode enabled
Description: An uncommon driver was loaded on an endpoint running in test signing mode which may be an attempt to terminate the EDR or install rootkit.
