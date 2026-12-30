# Suspicious module load using direct syscall

ID: analytics/suspicious-module-load-using-direct-syscall
Severity: Low
Type: analytics_bioc
MITRE: Native API (T1106)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Direct Syscall Analytics

A module was loaded to a process using a direct syscall.

## Goal

An attacker might try to use direct syscalls to evade detection and load a malicious module to a legitimate program.

## Response

Investigate the direct syscall mapped image to verify if it is malicious. Investigate the loaded module to verify if it is malicious.

## Variation 1: A module was loaded to an unsigned process by using a direct syscall

Name: A module was loaded to an unsigned process by using a direct syscall
Severity: Medium
Description: A module was loaded to an unsigned process using a direct syscall.
