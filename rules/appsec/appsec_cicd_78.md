# GitLab CI/CD accesses cloud provider using insecure long-term credentials

ID: appsec/appsec_cicd_78
Severity: Medium
Tags: cortex-cloud, appsec

Long-term credentials intended to be used by GitLab CI/CD to authenticate to a cloud provider account are stored on GitLab as variables. This increases the impact of credential theft, since stolen credentials can be used long after a pipeline run is complete.
