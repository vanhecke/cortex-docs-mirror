# Uncommon RMM vendor signed Process Execution

ID: analytics/uncommon-rmm-vendor-signed-process-execution
Severity: Informational
Type: analytics_bioc
MITRE: Remote Access Tools (T1219)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR RMM Analytics

An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was observed running on the endpoint. This RMM vendor has not been widely seen across the organization.

## Goal

Accessing a remote machine with full interactive graphic interface capabilities.

## Response

Check if the RMM product usage is approved in the organization. Ask the owners of the machine if they knowingly used this software. Investigate why the software was being used. Check if it was executed remotely or locally.

## Variation 1: Uncommon RMM vendor signed Process Execution downloaded from a low-reputation source

Name: Uncommon RMM vendor signed Process Execution downloaded from a low-reputation source
Severity: Medium
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was downloaded from a rarely-seen internet source on a low-reputation top-level domain, or was reached from a referring web page on such a domain, and executed on the endpoint.

## Variation 2: Uncommon RMM vendor signed Process Execution with a control server on a low-reputation domain

Name: Uncommon RMM vendor signed Process Execution with a control server on a low-reputation domain
Severity: Medium
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was observed running on the endpoint with a command line specifying a control or relay server on a low-reputation top-level domain. This RMM vendor has not been widely seen across the organization.

## Variation 3: Uncommon RMM vendor signed Process Execution masquerading as a trusted process

Name: Uncommon RMM vendor signed Process Execution masquerading as a trusted process
Severity: Medium
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was observed running on the endpoint under a file name that impersonates a trusted operating-system or application binary. This RMM vendor has not been widely seen across the organization.

## Variation 4: Uncommon RMM vendor signed Process Execution downloaded from a rarely-seen source

Name: Uncommon RMM vendor signed Process Execution downloaded from a rarely-seen source
Severity: Low
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was downloaded from an internet source that is rarely seen both in the organization and across tenants, and executed on the endpoint.

## Variation 5: Uncommon RMM vendor signed Process Execution renamed from its original file name

Name: Uncommon RMM vendor signed Process Execution renamed from its original file name
Severity: Low
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was observed running on the endpoint under a file name that differs from the original name embedded in the binary, in a renaming pattern that is rarely seen across tenants.

## Variation 6: Uncommon RMM vendor signed Process Execution with a rarely-seen control server

Name: Uncommon RMM vendor signed Process Execution with a rarely-seen control server
Severity: Low
Description: An uncommon process signed by a Remote Monitoring and Management (RMM) vendor was observed running on the endpoint with a command line specifying a control or relay server that is rarely seen in the organization.

## Variation 7: Uncommon RMM vendor signed Process Execution launched by a scripting engine

Name: Uncommon RMM vendor signed Process Execution launched by a scripting engine
Description: An uncommon Remote Monitoring and Management (RMM) product was launched by a scripting engine such as PowerShell, WScript or CScript, and was not started by its own vendor's management agent. This RMM tool has not been widely seen across the organization.
