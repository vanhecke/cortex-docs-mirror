# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 2 of 10
## List AppSec policies

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for `findingTypes`, `actions`, or `triggers`, repeat the parameter (for example, `triggers=pr\&triggers=cicd`). Comma-separated values are not supported.\
> \
> **Required role:** Any role with AppSec Policies (`app_sec_policies_view`) set to View.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

