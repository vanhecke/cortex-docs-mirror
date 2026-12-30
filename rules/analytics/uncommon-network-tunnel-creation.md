# Uncommon network tunnel creation

ID: analytics/uncommon-network-tunnel-creation
Severity: Informational
Type: analytics_bioc
MITRE: Protocol Tunneling (T1572)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Url Logs

An uncommon network tunnel was established.

## Goal

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Response

Review the external IP/domain using known intelligence tools. Investigate the causality of the process and its user ID to find uncommon behaviors. Search for processes or files that were created by this SSH instance.

## Variation 1: Uncommon network tunnel creation

Description: An uncommon network tunnel was established using ACS_ssh.exe.

## Variation 2: Uncommon SSH tunnel to unpopular IP address

Name: Uncommon SSH tunnel to unpopular IP address
Severity: Low
Description: An uncommon SSH tunnel was established to an unpopular remote IP address at the organization.

## Variation 3: An uncommon network tunnel was established over the default SSH port

Name: An uncommon network tunnel was established over the default SSH port
Severity: Low
Description: An unpopular process and command line created a network tunnel over the default SSH port.
