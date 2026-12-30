# Possible Privilege Escalation using Delegated MSA account

ID: analytics/possible-privilege-escalation-using-delegated-msa-account
Severity: Informational
Type: analytics
MITRE: Account Manipulation (T1098)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

An attacker might abuse dMSA account to escalate its privileges.

## Goal

Attackers may leverage dMSA account migration process to escalate privileges.

## Response

Confirm that the user is authorized to create and modify dMSA accounts in the domain. Verify the user should have permissions on the OU under which the dMSA account was created. Validate that the dMSA account should be created under the OU that appeared in the log (use the GUID). Verify that the user superseded an account, with the dMSA account, that should have superseded. Check the GUID of the dMSA object to get the account itself (can be viewed also in computer account creation event). Check what is the superseded account in the attribute 'msDS-ManagedAccountPrecededByLink' of the dMSA object. Investigate the host that initiated the dMSA account migration process for malicious activity.

## Variation 1: Possible Privilege Escalation using Delegated MSA account attempt

Name: Possible Privilege Escalation using Delegated MSA account attempt
Severity: Medium
