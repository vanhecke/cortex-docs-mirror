# Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer

ID: analytics/uncommon-ntwritevirtualmemoryremote-api-invocation-with-a-pe-header-buffer
Severity: Low
Type: analytics_bioc
MITRE: Process Injection: Portable Executable Injection (T1055.002)
Tactics: Stealth (TA0005), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Injection Analytics

A process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Goal

Gain code execution on the host in the context of another process.

## Response

Investigate the acting process for other malicious activities. Check if the target process was injected and for anomalies in its behavior after this event.

## Variation 1: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an office process

Name: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an office process
Severity: High
Description: An office process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Variation 2: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an injected thread

Name: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an injected thread
Severity: Medium
Description: An injected thread wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Variation 3: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from a LOLBIN process

Name: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from a LOLBIN process
Severity: Medium
Description: A LOLBIN process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Variation 4: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process by an AI agent

Name: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process by an AI agent
Severity: Medium
Description: An unsigned process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Variation 5: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process

Name: Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process
Severity: Medium
Description: An unsigned process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.
