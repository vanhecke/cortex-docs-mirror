# Attempt to execute a command on a remote host using PsExec.exe
Sev: Low
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services: SMB/Windows Admin Shares (T1021.002); System Services: Service Execution (T1569.002)
ReqData: XDR Agent
Tags: Malicious Service Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/attempt-to-execute-a-command-on-a-remote-host-using-psexec-exe

## Description

There was an attempt to run a command on a remote host using PsExec.exe.

## Attacker's goals

Execute commands and run processes remotely.

## Investigative actions

Confirm that the connection is benign and occurred as a part of normal behavior.

## Variations (fields that differ from the rule above)

### Attempt to execute a command on a remote host using PsExec.exe

**Description:**
There was an attempt to run a command on a remote host using PsExec.exe., the connection to the remote host was successful.
