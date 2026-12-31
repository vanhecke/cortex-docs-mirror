# Potential Adversary-in-the-Middle (AiTM) phishing
Sev: Informational
Tactic: Credential Access (TA0006); Initial Access (TA0001)
Tech: Adversary-in-the-Middle (T1557); Phishing (T1566)
ReqData: XDR Agent
DetMods: Identity Threat Module
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/potential-adversary-in-the-middle-aitm-phishing

## Description

An endpoint browser connected to an external host, and within a short timeframe, an Identity Provider (IdP) authentication originated from that same IP address. This correlation is indicative of an Adversary-in-the-Middle (AiTM) reverse proxy.

## Attacker's goals

Adversaries utilize reverse-proxy phishing frameworks to intercept and relay a victim's authentication traffic. This allows them to capture plaintext credentials and valid session tokens, effectively bypassing multi-factor authentication (MFA).

## Investigative actions

Investigate the external host the browser connected to; determine if it is a legitimate service normally associated with the IdP. Analyze the shared IP and destination hostname for indicators of phishing infrastructure, such as recently registered domains, typo-squatted URLs, or hosting on known VPS providers. Contact the user to verify if they recently clicked an unexpected link or authenticated to an unusual login page (users often will not know the specific host they routed through). If malicious activity is confirmed, immediately revoke all active session tokens for the user and force a reset of their credentials and MFA enrollments. Block the malicious domain/IP across network controls and monitor the environment for subsequent unauthorized access.

## Variations (fields that differ from the rule above)

### Potential Adversary-in-the-Middle (AiTM) phishing with suspicious authentication characteristics
Sev: Low
