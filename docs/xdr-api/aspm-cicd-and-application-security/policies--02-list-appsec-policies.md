# Policies

Path: Cortex XDR 6.x APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/aspm-cicd-and-application-security/policies
Part: 2 of 10
## List AppSec policies

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for `findingTypes`, `actions`, or `triggers`, repeat the parameter (for example, `triggers=pr\&triggers=cicd`). Comma-separated values are not supported.\
> \
> **Required role:** Any role with AppSec Policies (`app_sec_policies_view`) set to View.\
> \
> **Required license:** Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

