# A contained executable was executed by an unusual process
Sev: Medium
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Escape to Host (T1611); Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-contained-executable-was-executed-by-an-unusual-process

## Description

A Docker-contained executable from a mounted share was executed on a host. Running a contained executable is highly dangerous and atypical.

## Attacker's goals

Gain high privileged command execution on the host machine via one of its running containers.

## Investigative actions

Check what actions were made after the suspicious file execution. Investigate the contained process and its process tree.

## Variations (fields that differ from the rule above)

### A contained executable was executed by the Linux kernel thread daemon
Sev: High

**Description:**
A contained executable in a cloud machine was executed by the Linux kernel thread daemon. This behavior is suspicious as it may be a result of an attacker attempting to escape from a container, as the kernel thread daemon is usually used to spawn kernel processes only.

### A contained executable was executed by the Linux kernel thread daemon
Sev: High

**Description:**
A contained executable was executed by the Linux kernel thread daemon. This behavior is suspicious as it may be a result of an attacker attempting to escape from a container, as the kernel thread daemon is usually used to spawn kernel processes only.

### A contained executable was executed by an unusual process

**Description:**
A Docker-contained executable from a mounted share on a cloud machine was executed on a host. Running a contained executable is highly dangerous and atypical.
