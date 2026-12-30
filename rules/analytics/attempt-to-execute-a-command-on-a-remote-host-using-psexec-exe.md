# Attempt to execute a command on a remote host using PsExec.exe

ID: analytics/attempt-to-execute-a-command-on-a-remote-host-using-psexec-exe
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: SMB/Windows Admin Shares (T1021.002), System Services: Service Execution (T1569.002)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent
Tags: Malicious Service Analytics

There was an attempt to run a command on a remote host using PsExec.exe.

## Goal

Execute commands and run processes remotely.

## Response

Confirm that the connection is benign and occurred as a part of normal behavior.

## Variation 1: Attempt to execute a command on a remote host using PsExec.exe

Description: There was an attempt to run a command on a remote host using PsExec.exe., the connection to the remote host was successful.
