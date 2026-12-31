# Unusual CIM repository file access
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552); OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Microsoft SCCM Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-cim-repository-file-access

## Description

An uncommon process accessed the CIM repository file, potentially to retrieve stored NNA credentials for unauthorized use.

## Attacker's goals

Attackers can retrieve plaintext domain credentials, which may be used for proxying tools into the environment over command and control (C2). If the credentials are overprivileged, this technique may enable lateral movement to other clients or sensitive systems. Determine whether this was a legitimate action.

## Investigative actions

Follow process, user, and host activities. Investigate if the retrieved credentials match any known accounts or if there is any abnormal access to distribution points or other critical resources. Verify the presence of unauthorized tools or processes like SharpDPAPI or SharpSCCM that could have been used for credential extraction or decryption. Review relevant system logs (event logs, SCCM logs, etc.) for any signs of unusual activity or access patterns related to the NAA or other credentials.

## Variations (fields that differ from the rule above)

### Suspicious CIM repository file access
Sev: Medium

**Description:**
An unusual process with suspicious characteristics accessed the CIM repository file, causing this attempt to be flagged as suspicious.
