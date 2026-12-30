# Remote PsExec-like command execution

ID: analytics/remote-psexec-like-command-execution
Severity: Informational
Type: analytics_bioc
MITRE: Remote Services (T1021), System Services: Service Execution (T1569.002), Lateral Tool Transfer (T1570)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent
Tags: Impacket Analytics

A remotely triggered service initiated a command execution in a PsExec-like manner by a host that rarely triggers services to other remote hosts.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the RPC call from the source host and understand which software initiated it.

## Variation 1: Remote PsExec-like LOLBIN command execution from an unsigned non-standard PsExec service

Name: Remote PsExec-like LOLBIN command execution from an unsigned non-standard PsExec service
Severity: High

## Variation 2: Remote PsExec-like LOLBIN command execution from a signed non-standard PsExec service

Name: Remote PsExec-like LOLBIN command execution from a signed non-standard PsExec service
Severity: Medium

## Variation 3: Remote PsExec-like command execution from an unsigned non-standard PsExec service

Name: Remote PsExec-like command execution from an unsigned non-standard PsExec service
Severity: Medium

## Variation 4: Remote PsExec-like command execution from a signed non-standard PsExec service

Name: Remote PsExec-like command execution from a signed non-standard PsExec service
Severity: Low

## Variation 5: Remote PsExec command execution

Name: Remote PsExec command execution
Severity: Low
