# Uncommon SSH session was established
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071); Non-Standard Port (T1571)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-ssh-session-was-established

## Description

An uncommon SSH session was established.

## Attacker's goals

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Investigative actions

Review the external IP/domain using known intelligence tools. Investigate the causality of the process and its user ID to find uncommon behaviors. Search for processes or files that were created by this SSH instance.

## Variations (fields that differ from the rule above)

### An Uncommon SSH session was established using a rare server HASSH for the ssh server

**Description:**
An Uncommon SSH session was established using a rare server HASSH for the ssh server.

### An Uncommon SSH session was established using a rare client HASSH for the agent

**Description:**
An uncommon SSH session was established using a rare client HASSH for the agent.

### An Uncommon SSH session was established using a rare request banner for the agent

**Description:**
An Uncommon SSH session was established using a rare request banner for the agent.

### An Uncommon SSH session was established using a rare Response banner for the ssh server

**Description:**
An Uncommon SSH session was established using a rare Response banner for the ssh server.

### An Uncommon SSH session was established using a rare Response banner

**Description:**
An Uncommon SSH session was established using a rare Response banner.

### An Uncommon SSH session was established using a rare request banner

**Description:**
An Uncommon SSH session was established using a rare request banner.

### An Uncommon SSH session was established using a rare Client HASSH

**Description:**
An uncommon SSH session was established using a rare client HASSH.

### An Uncommon SSH session was established using a rare Server HASSH

**Description:**
An Uncommon SSH session was established using a rare Server HASSH.

### A suspicious SSH session was established

**Description:**
A suspicious SSH session was established to a globally rare external IP using a nonstandard SSH port.

### An Uncommon SSH session was established to a rare IP address

**Description:**
An uncommon SSH session was established to a rare remote IP address.

### An Uncommon SSH session was established using a nonstandard SSH port

**Description:**
An uncommon SSH session was established with a destination port using a nonstandard SSH port.

### Uncommon SSH session was established to a rare internal IP

**Description:**
An uncommon SSH session was established to a rare internal IP.

### Uncommon SSH session was established that involved a higher than usual volume

**Description:**
Uncommon SSH session was established that involved a higher than usual volume.

### Uncommon SSH session was established to an internal IP
Sev: Informational

**Description:**
An uncommon SSH session was established to an internal IP.
