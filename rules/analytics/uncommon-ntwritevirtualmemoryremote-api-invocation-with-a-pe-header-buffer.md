# Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer
Sev: Low
Tactic: Stealth (TA0005); Privilege Escalation (TA0004)
Tech: Process Injection: Portable Executable Injection (T1055.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-ntwritevirtualmemoryremote-api-invocation-with-a-pe-header-buffer

## Description

A process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

## Attacker's goals

Gain code execution on the host in the context of another process.

## Investigative actions

Investigate the acting process for other malicious activities. Check if the target process was injected and for anomalies in its behavior after this event.

## Variations (fields that differ from the rule above)

### Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an office process
Sev: High

**Description:**
An office process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

### Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an injected thread
Sev: Medium

**Description:**
An injected thread wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

### Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from a LOLBIN process
Sev: Medium

**Description:**
A LOLBIN process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

### Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process by an AI agent
Sev: Medium

**Description:**
An unsigned process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.

### Uncommon NtWriteVirtualMemoryRemote API invocation with a PE header buffer from an unsigned process
Sev: Medium

**Description:**
An unsigned process wrote a PE header to another process by calling the NtWriteVirtualMemoryRemote API function.
