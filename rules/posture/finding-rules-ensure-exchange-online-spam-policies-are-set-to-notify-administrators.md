# Ensure Exchange Online Spam Policies are set to notify administrators

ID: posture/finding-rules-ensure-exchange-online-spam-policies-are-set-to-notify-administrators
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set Exchange Online Spam Policies to notify administrators of spam detections. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set the Exchange Online Spam Policies: Navigate to Microsoft 365 Defender https://security.microsoft.com. Click to expand Email & collaboration select Policies & rules. On the Policies & rules page, under Polices select Anti-spam. Click on the Anti-spam outbound policy (default). Select Edit protection settings then under Notifications Check Send a copy of outbound messages that exceed these limits to these users and groups then enter the desired email addresses. Check Notify these users and groups if a sender is blocked due to sending outbound spam then enter the desired email addresses. Click Save. To set the Exchange Online Spam Policies using PowerShell: Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command: $BccEmailAddress = @("INSERT-EMAIL")$NotifyEmailAddress = @("INSERT-EMAIL") Set-HostedOutboundSpamFilterPolicy -Identity Default -BccSuspiciousOutboundAdditionalRecipients $BccEmailAddress -BccSuspiciousOutboundMail $true -NotifyOutboundSpam $true -NotifyOutboundSpamRecipients $NotifyEmailAddress
