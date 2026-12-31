# Unpopular rsync process execution
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Hidden Files and Directories (T1564.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unpopular-rsync-process-execution

## Description

An unpopular rsync process was executed on the host.

## Attacker's goals

Attackers may attempt to transfer tools or other files to a compromised host.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Unpopular rsync process execution in a Kubernetes Pod
