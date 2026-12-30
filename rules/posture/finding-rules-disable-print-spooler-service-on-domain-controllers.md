# Disable Print spooler service on domain controllers

ID: posture/finding-rules-disable-print-spooler-service-on-domain-controllers
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disable Print spooler service on domain controllers, Enhances security by disabling the Print spooler service, a common attack vector, on domain controllers. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of exposed entities to discover which of your domain controllers has the Print spooler service enabled. Take appropriate action on the at-risk domain controllers and actively remove the Print spooler service either manually, through group policy or other types of remote commands. Make sure to investigate your Print spooler settings, configurations and dependencies before disabling this service and preventing active printing workflows. To achieve a full score, you must remediate all exposed entities.
