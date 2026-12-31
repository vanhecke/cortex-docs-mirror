# Possible authentication coercion
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Forced Authentication (T1187); Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-authentication-coercion

## Description

An unusual Remote Procedure Call (RPC) was made to potentially cause authentication coercion.

## Attacker's goals

An attacker can abuse Remote Procedure Calls to coerce authentication from servers.

## Investigative actions

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Check for unusual connections from {actor_remote_ip} to other servers in the network. Check for logged-in users to {actor_remote_ip} and investigate their actions. Check for indicators of compromise on {actor_remote_ip}.

## Variations (fields that differ from the rule above)

### Possible authentication coercion from an unconstrained delegation server to a sensitive server
Sev: Medium

**Description:**
An unusual Remote Procedure Call (RPC) was made towards a sensitive server, to potentially cause authentication coercion.

### Possible authentication coercion to a sensitive server
Sev: Low

**Description:**
An unusual Remote Procedure Call (RPC) was made towards a sensitive server, to potentially cause authentication coercion.
