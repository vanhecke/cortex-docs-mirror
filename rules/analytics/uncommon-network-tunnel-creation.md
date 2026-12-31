# Uncommon network tunnel creation
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Protocol Tunneling (T1572)
ReqData: Palo Alto Networks Url Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 12 Hours
src: analytics-alerts/alerts-by-name/uncommon-network-tunnel-creation

## Description

An uncommon network tunnel was established.

## Attacker's goals

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Investigative actions

Review the external IP/domain using known intelligence tools. Investigate the causality of the process and its user ID to find uncommon behaviors. Search for processes or files that were created by this SSH instance.

## Variations (fields that differ from the rule above)

### Uncommon network tunnel creation

**Description:**
An uncommon network tunnel was established using ACS_ssh.exe.

### Uncommon SSH tunnel to unpopular IP address
Sev: Low

**Description:**
An uncommon SSH tunnel was established to an unpopular remote IP address at the organization.

### An uncommon network tunnel was established over the default SSH port
Sev: Low

**Description:**
An unpopular process and command line created a network tunnel over the default SSH port.
