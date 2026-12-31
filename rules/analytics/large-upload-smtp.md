# Large Upload (SMTP)
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
ActP: 14 Days
TestP: 1 Day
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/large-upload-smtp

## Description

The endpoint, which is not an internal SMTP server, emailed an excessive amount of data from your network.

## Attacker's goals

Transfer data they have stolen from your network to a location that is convenient and useful to him.

## Investigative actions

Identify the process/user performing the data transfer to determine if the transfer is sanctioned. Verify that the source is not a mail server. Check if the target address represents a mail service that rarely used in the organization. If so, this might indicate on file exfiltration attempt.

## Variations (fields that differ from the rule above)

### Large Upload (SMTP)
Sev: Informational
