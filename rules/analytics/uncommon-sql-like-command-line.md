# Uncommon SQL like command line

ID: analytics/uncommon-sql-like-command-line
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Uncommon SQL query in command line of an executed process.

## Goal

An attacker may use SQL queries to steal information stored at the target databases.

## Response

Check if the CGO (Causality Group Owner) is known for running SQL queries in the organization.

## Variation 1: Uncommon SQL like command line executed by a remote actor

Name: Uncommon SQL like command line executed by a remote actor
Severity: Medium
Description: Uncommon SQL query in command line of a process which executed remotely.

## Variation 2: Uncommon SQL like command line executed by an RMM tool

Name: Uncommon SQL like command line executed by an RMM tool
Severity: Medium
Description: Uncommon SQL query in command line of a process executed by a Remote Monitoring & Management tool.

## Variation 3: Uncommon SQL like command line executed by an uncommon CGO by an AI agent

Name: Uncommon SQL like command line executed by an uncommon CGO by an AI agent
Severity: Low

## Variation 4: Uncommon SQL like command line executed by an uncommon CGO

Name: Uncommon SQL like command line executed by an uncommon CGO
Severity: Low
