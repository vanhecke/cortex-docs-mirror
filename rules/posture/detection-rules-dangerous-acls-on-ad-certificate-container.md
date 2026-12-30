# Dangerous ACLs on AD certificate container

ID: posture/detection-rules-dangerous-acls-on-ad-certificate-container
Severity: Critical
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0006 (TA0006) (TA0006), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-default permissions on AD Certificate Services PKI containers (NTAuthCertificates, Public Key Services, Certification Authorities). Unauthorized access can be abused to manipulate the PKI trust chain.

## Response

Remove non-default permissions from the certificate container. Only Enterprise Admins and Cert Publishers should have permissions on PKI containers. Review ACEs using ADSI Edit on CN=Public Key Services,CN=Services,CN=Configuration.
