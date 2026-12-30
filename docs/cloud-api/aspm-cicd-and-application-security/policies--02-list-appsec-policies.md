# Policies

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/policies
Part: 2 of 10
## List AppSec policies

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for `findingTypes`, `actions`, or `triggers`, repeat the parameter (for example, `triggers=pr\&triggers=cicd`). Comma-separated values are not supported.\
> \
> **Required role:** Any role with AppSec Policies (`app_sec_policies_view`) set to View.\
> \
> > #### Required license:\
> >\
> > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

