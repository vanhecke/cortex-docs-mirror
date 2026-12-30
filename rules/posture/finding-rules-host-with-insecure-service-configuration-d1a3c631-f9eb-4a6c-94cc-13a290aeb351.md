# Host with insecure service configuration

ID: posture/finding-rules-host-with-insecure-service-configuration-d1a3c631-f9eb-4a6c-94cc-13a290aeb351
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies hosts (such as Domain Controllers) that have an insecure service configuration, such as running the Print Spooler service, lacking enforcement of LDAP, LDAPS, or SMB signing requirements, or having an unexpected UserAccountControl value.
