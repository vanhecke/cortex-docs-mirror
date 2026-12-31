# Remote PsExec-like command execution
Sev: Informational
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services (T1021); System Services: Service Execution (T1569.002); Lateral Tool Transfer (T1570)
ReqData: XDR Agent
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-psexec-like-command-execution

## Description

A remotely triggered service initiated a command execution in a PsExec-like manner by a host that rarely triggers services to other remote hosts.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network.

## Investigative actions

Investigate the processes being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which software initiated it.

## Variations (fields that differ from the rule above)

### Remote PsExec-like LOLBIN command execution from an unsigned non-standard PsExec service
Sev: High

### Remote PsExec-like LOLBIN command execution from a signed non-standard PsExec service
Sev: Medium

### Remote PsExec-like command execution from an unsigned non-standard PsExec service
Sev: Medium

### Remote PsExec-like command execution from a signed non-standard PsExec service
Sev: Low

### Remote PsExec command execution
Sev: Low
