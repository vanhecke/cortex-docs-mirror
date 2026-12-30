# Domain Controller doesn't require LDAP signing

ID: posture/detection-rules-domain-controller-doesn-t-require-ldap-signing
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers where LDAP signing is not required. Without LDAP signing, network traffic is susceptible to manipulation and relay attacks.

## Response

Enable LDAP signing on the Domain Controller by configuring the 'Domain controller: LDAP server signing requirements' Group Policy setting to 'Require signing'. This can be found under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options. After applying the policy, restart the Domain Controller to enforce the change.
