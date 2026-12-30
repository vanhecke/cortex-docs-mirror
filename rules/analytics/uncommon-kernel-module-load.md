# Uncommon kernel module load

ID: analytics/uncommon-kernel-module-load
Severity: Informational
Type: analytics_bioc
MITRE: Rootkit (T1014)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Loading of a kernel module using the modprobe command.

## Goal

Gain persistence using the kernel module.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: Uncommon kernel module load in a Kubernetes pod

Name: Uncommon kernel module load in a Kubernetes pod
