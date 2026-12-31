# Uncommon SQL like command line
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-sql-like-command-line

## Description

Uncommon SQL query in command line of an executed process.

## Attacker's goals

An attacker may use SQL queries to steal information stored at the target databases.

## Investigative actions

Check if the CGO (Causality Group Owner) is known for running SQL queries in the organization.

## Variations (fields that differ from the rule above)

### Uncommon SQL like command line executed by a remote actor
Sev: Medium

**Description:**
Uncommon SQL query in command line of a process which executed remotely.

### Uncommon SQL like command line executed by an RMM tool
Sev: Medium

**Description:**
Uncommon SQL query in command line of a process executed by a Remote Monitoring & Management tool.

### Uncommon SQL like command line executed by an uncommon CGO by an AI agent
Sev: Low

### Uncommon SQL like command line executed by an uncommon CGO
Sev: Low
