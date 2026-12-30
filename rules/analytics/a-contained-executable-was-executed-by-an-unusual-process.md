# A contained executable was executed by an unusual process

ID: analytics/a-contained-executable-was-executed-by-an-unusual-process
Severity: Medium
Type: analytics_bioc
MITRE: Escape to Host (T1611), Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent

A Docker-contained executable from a mounted share was executed on a host. Running a contained executable is highly dangerous and atypical.

## Goal

Gain high privileged command execution on the host machine via one of its running containers.

## Response

Check what actions were made after the suspicious file execution. Investigate the contained process and its process tree.

## Variation 1: A contained executable was executed by the Linux kernel thread daemon

Name: A contained executable was executed by the Linux kernel thread daemon
Severity: High
Description: A contained executable in a cloud machine was executed by the Linux kernel thread daemon. This behavior is suspicious as it may be a result of an attacker attempting to escape from a container, as the kernel thread daemon is usually used to spawn kernel processes only.

## Variation 2: A contained executable was executed by the Linux kernel thread daemon

Name: A contained executable was executed by the Linux kernel thread daemon
Severity: High
Description: A contained executable was executed by the Linux kernel thread daemon. This behavior is suspicious as it may be a result of an attacker attempting to escape from a container, as the kernel thread daemon is usually used to spawn kernel processes only.

## Variation 3: A contained executable was executed by an unusual process

Description: A Docker-contained executable from a mounted share on a cloud machine was executed on a host. Running a contained executable is highly dangerous and atypical.
