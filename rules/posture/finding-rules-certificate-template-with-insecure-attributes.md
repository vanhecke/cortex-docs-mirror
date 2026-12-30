# Certificate template with insecure attributes

ID: posture/finding-rules-certificate-template-with-insecure-attributes
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Captures Active Directory Certificate Services (AD CS) certificate template attribute configurations and computes ESC vulnerability flags. This finding identifies templates with insecure attributes such as CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT (ESC1 prerequisite) or CT_FLAG_NO_SECURITY_EXTENSION (ESC9). It serves as the data source for detection rules that identify specific insecure attribute combinations.
