# Unicode RTL Override Character
Sev: High
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information (T1027)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unicode-rtl-override-character

## Description

An attacker may use a special right-to-left (RTL) override character to trick users into executing malicious files that look like benign file types.

## Attacker's goals

Trick users into executing malicious files by making their file types seem benign.

## Investigative actions

Investigate the executed process. There is no reason for benign files to contain the Unicode right-to-left override character in their name.
