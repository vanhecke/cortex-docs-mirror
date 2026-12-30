# Trust with insecure configuration

ID: posture/finding-rules-trust-with-insecure-configuration
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Captures Active Directory domain trust configuration attributes and computes insecure configuration flags. This finding identifies trusts with dangerous attributes (TGT delegation, PIM trust), legacy NT4 compatible trusts, disabled SID filtering, and inactive trusts. It serves as the data source for detection rules that identify specific trust misconfiguration patterns.
