# Possible authentication coercion

ID: analytics/possible-authentication-coercion
Severity: Informational
Type: analytics_bioc
MITRE: Forced Authentication (T1187), Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

An unusual Remote Procedure Call (RPC) was made to potentially cause authentication coercion.

## Goal

An attacker can abuse Remote Procedure Calls to coerce authentication from servers.

## Response

Check for a suspicious process on the initiator. Check if the source host is a vulnerability scanner. Check for unusual connections from {actor_remote_ip} to other servers in the network. Check for logged-in users to {actor_remote_ip} and investigate their actions. Check for indicators of compromise on {actor_remote_ip}.

## Variation 1: Possible authentication coercion from an unconstrained delegation server to a sensitive server

Name: Possible authentication coercion from an unconstrained delegation server to a sensitive server
Severity: Medium
Description: An unusual Remote Procedure Call (RPC) was made towards a sensitive server, to potentially cause authentication coercion.

## Variation 2: Possible authentication coercion to a sensitive server

Name: Possible authentication coercion to a sensitive server
Severity: Low
Description: An unusual Remote Procedure Call (RPC) was made towards a sensitive server, to potentially cause authentication coercion.
