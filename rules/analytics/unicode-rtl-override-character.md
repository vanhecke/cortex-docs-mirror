# Unicode RTL Override Character

ID: analytics/unicode-rtl-override-character
Severity: High
Type: analytics_bioc
MITRE: Obfuscated Files or Information (T1027)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

An attacker may use a special right-to-left (RTL) override character to trick users into executing malicious files that look like benign file types.

## Goal

Trick users into executing malicious files by making their file types seem benign.

## Response

Investigate the executed process. There is no reason for benign files to contain the Unicode right-to-left override character in their name.
