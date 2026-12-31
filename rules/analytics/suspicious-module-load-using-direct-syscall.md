# Suspicious module load using direct syscall
Sev: Low
Tactic: Execution (TA0002)
Tech: Native API (T1106)
ReqData: XDR Agent
Tags: Direct Syscall Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-module-load-using-direct-syscall

## Description

A module was loaded to a process using a direct syscall.

## Attacker's goals

An attacker might try to use direct syscalls to evade detection and load a malicious module to a legitimate program.

## Investigative actions

Investigate the direct syscall mapped image to verify if it is malicious. Investigate the loaded module to verify if it is malicious.

## Variations (fields that differ from the rule above)

### A module was loaded to an unsigned process by using a direct syscall
Sev: Medium

**Description:**
A module was loaded to an unsigned process using a direct syscall.
