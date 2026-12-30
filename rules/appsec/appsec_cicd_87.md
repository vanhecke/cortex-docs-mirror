# CircleCI accesses cloud provider using insecure long-term credentials

ID: appsec/appsec_cicd_87
Severity: Medium
Tags: cortex-cloud, appsec

CircleCI uses long-term credentials to authenticate cloud service providers when running pipeline jobs. These credentials are stored as environment variables in CircleCI. Attackers who gain access to a user with write permissions can expose these secrets, allowing them long term access to the cloud service provider.
