# Possible Privilege Escalation using Delegated MSA account
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-privilege-escalation-using-delegated-msa-account

## Description

An attacker might abuse dMSA account to escalate its privileges.

## Attacker's goals

Attackers may leverage dMSA account migration process to escalate privileges.

## Investigative actions

Confirm that the user is authorized to create and modify dMSA accounts in the domain. Verify the user should have permissions on the OU under which the dMSA account was created. Validate that the dMSA account should be created under the OU that appeared in the log (use the GUID). Verify that the user superseded an account, with the dMSA account, that should have superseded. Check the GUID of the dMSA object to get the account itself (can be viewed also in computer account creation event). Check what is the superseded account in the attribute 'msDS-ManagedAccountPrecededByLink' of the dMSA object. Investigate the host that initiated the dMSA account migration process for malicious activity.

## Variations (fields that differ from the rule above)

### Possible Privilege Escalation using Delegated MSA account attempt
Sev: Medium
