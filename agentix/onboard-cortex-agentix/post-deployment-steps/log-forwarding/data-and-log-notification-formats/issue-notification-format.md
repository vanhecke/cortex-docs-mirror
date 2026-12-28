---
description: >-
  Review Cortex AgentiX issue notification formats for email, Slack, Splunk,
  Amazon S3, Amazon SQS, webhooks, and CEF-formatted syslog messages.
tags:
  - cortex-agentix
---

# Issue notification format

Issues can be forwarded to the following:

* Email distribution list
* Syslog server
* Slack
* Splunk, Amazon SQS, Amazon S3, AWS Security Hub, or Webhook

### Email account<br>

Cortex AgentiX sends issues to email accounts based on the settings you configure. Email messages also include an issue code snippet of the fields according to the columns in the Issue table.

The notification format is as follows:

* If only one issue exists in the queue, a single-issue email format is sent.
* If more than one issue was grouped in the time frame, all the issues in the queue are forwarded together in a grouped email format.

Single-issue email message<br>

```
Email Subject: Issue: <issue_name>
	Email Body:
	    Issue Name: Suspicious Process Creation
	    Severity: High
	    Source: Correlation
	    Category: Malware 
	    Action: Detected
	    Host: <host name>
	    Username:<user name>
	    Excluded: No
	    Starred: Yes 
	    Issue: <link to the tenant issue view>
	    Case: <link to the tenant case view>
```

Single-issue email message with asset

```
Email Subject: Issue: <issue_name>
	Email Body:
	    Issue Name: Suspicious Process Creation
	    Severity: High
        Remediation: N/A
       Initial Evidence: N/A
        Asset 1:
           Asset ID: e2c48011383e2d606d66e564d7ca523e638422f90c1dc09ae33af9015d8afd17
           Asset Name: holodeck_agent-d40088a128624a
           Asset Account: Other
           Asset External Provider ID: N/A
           Asset Tags: N/A
        Source: Correlation
	    Category: Malware 
	    Action: Detected
	    Host: <host name>
	    Username:<user name>
	    Excluded: No
	    Starred: Yes 
	    Issue: <link to the tenant issue view>
	    Case: <link to the tenant case view>
```

Grouped issue email message

```
Email Subject: Issues: <first_highest_severity_issue> + x others
	Email Body:
	   Issue Name: Suspicious Process Creation
	   Severity: High
	   Source: Correlation
	   Category: MalwareAction: Detected
	   Host: <host name>
	   Username:<user name>
	   Excluded:No
	   Starred: Yes
	   Issue: <link to the tenant issue view>
           Case: <link to the tenant case view>
	   Issue Name: Behavioral Threat Protection
	   Issue ID: 2412
	   Description: A really cool detection
	   Severity: Medium
	   Source: Correlation
	   Category: Exploit
	   Action: Prevented
	   Host: <host name>
	   Starred: Yes
	   Case: <link to the tenant issue view>
	   Issue: <link to the tenant case view>
	   Notification Name: “My notification policy 2 ”
	   Notification Description: “Starred issues with medium severity”
```

Email attachment<br>

```json
{
    "original_issue_json":{
        "uuid":"<UUID Value>",
        "recordType":"threat",
        "customerId":"<Customer ID>",
        "severity":4,
        "...",
        
    "is_pcap":null,
    "contains_featured_host":[
        "NO"
    ],
    "contains_featured_user":[
        "YES"
    ],
    "contains_featured_ip":[
        "YES"
    ],
    "events_length":1,
    "is_excluded":false
    
}
```

### **Slack channel, Splunk, Amazon S3, Amazon SQS, Webhook**

You can send issue notifications to a single Slack contact or a Slack channel, or to Splunk, Amazon S3, Amazon SQS, or Webhook. Notifications are similar to the email format.

### AWS Security Hub

Issue notifications forwarded to AWS Security Hub are sent as findings in the AWS Security Finding Format (ASFF). For the field mapping and an example finding, see [AWS Security Hub finding format](aws-security-hub-finding-format).

### **Syslog receiver**

Issue notifications forwarded to a syslog receiver are sent in a CEF format RFC 5425.

| SECTION       | DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Syslog header | `<9>: PRI (considered a priority field)1: version number2020-03-22T07:55:07.964311Z: timestamp of when alert/log was sent cortexxdr: host` name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| CEF header    | `HEADER/Vendor="Palo Alto Networks" (as a constant string)HEADER/Device Product="Cortex XDR" (as a constant string)HEADER/Product Version= Cortex XDR version (2.0/2.1....)HEADER/Severity=(integer/0 - Unknown, 6 - Low, 8 - Medium, 9 - High)HEADER/Device Event Class ID=alert sourceHEADER/name =alert name`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| CEF body      | `end=timestamp shost=endpoint_name deviceFacility=facility cat=category externalId=external_id request=request cs1=initiated_by_process cs1Label=Initiated by (constant string) cs2=initiator_commande cs2Label=Initiator CMD (constant string) cs3=signature cs3Label=Signature (constant string) cs4=cgo_name cs4Label=CGO name (constant string) cs5=cgo_command cs5Label=CGO CMD (constant string) cs6=cgo_signature cs6Label=CGO Signature (constant string) dst=destination_ip dpt=destination_port src=source_ip spt=source_port fileHash=file_hash filePath=file_path targetprocesssignature=target_process_signature tenantname=tenant_name tenantCDLid=tenant_id CSPaccountname=account_name initiatorSha256=initiator_hash initiatorPath=initiator_path osParentName=parent_name osParentCmd=parent_command osParentSha256=parent_hash osParentSignature=parent_signature osParentSigner=parent_signer incident=incident_id act=action suser=actor_effective_username` |

EXAMPLE

```
end=timestamp shost=endpoint_name deviceFacility=facility cat=category externalId=external_id request=request cs1=initiated_by_process cs1Label=Initiated by (constant string) cs2=initiator_commande cs2Label=Initiator CMD (constant string) cs3=signature cs3Label=Signature (constant string) cs4=cgo_name cs4Label=CGO name (constant string) cs5=cgo_command cs5Label=CGO CMD (constant string) cs6=cgo_signature cs6Label=CGO Signature (constant string) dst=destination_ip dpt=destination_port src=source_ip spt=source_port fileHash=file_hash filePath=file_path targetprocesssignature=target_process_signature tenantname=tenant_name tenantCDLid=tenant_id CSPaccountname=account_name initiatorSha256=initiator_hash initiatorPath=initiator_path osParentName=parent_name osParentCmd=parent_command osParentSha256=parent_hash osParentSignature=parent_signature osParentSigner=parent_signer incident=incident_id act=action suser=actor_effective_username
```
