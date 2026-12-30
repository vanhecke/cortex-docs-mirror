# User with shadow credentials configured

ID: posture/detection-rules-user-with-shadow-credentials-configured
Severity: Medium
Type: Detection
Tactics: TA0003 (TA0003) (TA0003), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user and service accounts with the msDS-KeyCredentialLink attribute set. Shadow credentials allow authentication without the account password, potentially indicating a persistence mechanism set by an attacker using tools like Whisker or pyWhisker.

## Response

Verify whether Windows Hello for Business (WHfB) is enabled for this account. If WHfB is not in use, remove the msDS-KeyCredentialLink attribute as it may indicate unauthorized shadow credentials. Investigate how the attribute was set and check for signs of compromise.
