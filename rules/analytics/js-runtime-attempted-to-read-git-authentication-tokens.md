# JS runtime attempted to read Git authentication tokens
Sev: Medium
Tactic: Credential Access (TA0006); Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: JavaScript (T1059.007); Unsecured Credentials (T1552)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/js-runtime-attempted-to-read-git-authentication-tokens

## Description

A JavaScript runtime was used to execute a .js file that attempted to read Git personal authentication tokens via the 'gh auth token' command. This behavior is associated with the Mini Shai Hulud campaign, where attackers use lightweight JS engines to execute malicious package code and steal developer credentials.

## Attacker's goals

Steal Git personal authentication tokens to gain access to developer accounts and their associated repositories, enabling supply chain attacks.

## Investigative actions

Investigate the .js file executed by the JS runtime and determine if it is part of a legitimate package. Check if the Git authentication tokens were successfully exfiltrated. Review the package that triggered the execution for known malicious indicators. Check for other signs of the Mini Shai Hulud campaign on the host.

## Variations (fields that differ from the rule above)

### Uncommon JS runtime attempted to read Git authentication tokens
Sev: High
