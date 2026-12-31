# Uncommon kernel module load
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Rootkit (T1014)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-kernel-module-load

## Description

Loading of a kernel module using the modprobe command.

## Attacker's goals

Gain persistence using the kernel module.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Uncommon kernel module load in a Kubernetes pod
