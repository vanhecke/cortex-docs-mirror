# Potential NTLM Relay Attack

ID: analytics/potential-ntlm-relay-attack
Severity: Informational
Type: analytics
MITRE: Adversary-in-the-Middle: Name Resolution Poisoning and SMB Relay (T1557.001), Use Alternate Authentication Material: Pass the Hash (T1550.002)
Tactics: Credential Access (TA0006), Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple NTLM authentications were made to the same workstation and user from different IPs. This might indicate a potential NTLM Relay attack.

## Goal

The attacker is attempting a man-in-the-middle NTLM relay attack to intercept authentication attempts and move laterally within an environment.

## Response

Ensure that the alerted host is not a NAT device or proxy that replicates or forwards network traffic as part of its expected operational behavior. Check if the workstation supports weak, outdated versions of NTLM. Check for network activity to and from the suspicious IP address and workstation, to verify if they were compromised. Check for process activity to and from the suspicious IP address to verify if it was compromised. Check for changes in the network configurations, including indicators of poisoning attacks. Monitor closely the actions of the potentially compromised user account for any anomalous behavior.

## Variation 1: NTLM Relay Attack using a sensitive user and a vulnerable package

Name: NTLM Relay Attack using a sensitive user and a vulnerable package
Severity: Medium
Description: Multiple NTLM authentications were made to the same workstation and sensitive user from different IPs using a vulnerable NTLM package. This might indicate a potential NTLM Relay attack.

## Variation 2: Potential NTLM Relay Attack using a vulnerable package

Name: Potential NTLM Relay Attack using a vulnerable package
Severity: Low
Description: Multiple NTLM authentications were made to the same workstation and user from different IPs using a vulnerable NTLM package. This might indicate a potential NTLM Relay attack.

## Variation 3: Potential NTLM Relay Attack using a sensitive user

Name: Potential NTLM Relay Attack using a sensitive user
Severity: Low
Description: Multiple NTLM authentications were made to the same workstation and sensitive user from different IPs. This might indicate a potential NTLM Relay attack.
