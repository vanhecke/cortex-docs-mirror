# Azure application registered or consented with suspicious name resembling a trusted service
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Phishing (T1566); Phishing: Spearphishing Link (T1566.002); Steal Application Access Token (T1528)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-application-registered-or-consented-with-suspicious-name-resembling-a-trusted-service

## Description

A user authorized an application with a name designed to mimic a trusted service. Threat actors use deceptive naming in illicit consent grant attacks to trick users into granting broad permissions, enabling unauthorized data access and persistent account control without credentials.

## Attacker's goals

An adversary is attempting to trick users into granting OAuth consent to a malicious Azure application by using a display name that visually mimics a trusted service (e.g., using 0 instead of O, or Cyrillic characters). This allows the adversary to bypass primary authentication and gain delegated access to cloud resources and sensitive data.

## Investigative actions

Verify if the application is legitimate by checking its App ID against known Microsoft first-party application IDs. Compare the application display name character-by-character with the legitimate service name to identify typosquatting or homoglyphs. Check the application registration date (newly registered apps impersonating trusted names are highly suspicious). Audit the OAuth permissions (API scopes) requested by or granted to the application to determine the potential blast radius. Search email and message logs for possible phishing campaigns targeting the organization that might have delivered the consent link.

## Variations (fields that differ from the rule above)

### Azure application consent with name nearly identical to a trusted service
Sev: Medium

**Description:**
An identity consented permissions to an application whose display name differs by only one character from a known trusted service. This is a strong indicator of an OAuth consent phishing attack using homoglyph or typosquatting techniques.
