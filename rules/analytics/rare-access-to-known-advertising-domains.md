# Rare access to known advertising domains

ID: analytics/rare-access-to-known-advertising-domains
Severity: Informational
Type: analytics
MITRE: Application Layer Protocol (T1071), Software Extensions: Browser Extensions (T1176.001)
Tactics: Command and Control (TA0011), Persistence (TA0003)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

The endpoint performed many connections to unpopular advertising domains. This could indicate the presence of adware on the endpoint.

## Goal

Causing the user to view excessive advertising content.

## Response

Investigate the infected machine and search for suspicious browser extensions, see if changes were made to the homepage or if the browser is slower than usual, check whether sites that do not have ads usually, display ads when accessed from the possibly infected endpoint. Search for suspicious redirections or proxy configuration on the infected machine. Search for a C&C communication.

## Variation 1: Rare access to known advertising domains from a Rare User Agent

Name: Rare access to known advertising domains from a Rare User Agent
Description: The endpoint performed many connections to unpopular advertising domains from a rare user agent. This could indicate the presence of adware on the endpoint.

## Variation 2: Suspicious Rare access to known advertising domains

Name: Suspicious Rare access to known advertising domains
Severity: Low
