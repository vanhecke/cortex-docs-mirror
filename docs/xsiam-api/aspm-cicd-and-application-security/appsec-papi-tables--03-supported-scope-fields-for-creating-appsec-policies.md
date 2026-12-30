# Additional References

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Additional References
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/appsec-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/appsec-papi-tables
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/aspm-cicd-and-application-security/appsec-papi-tables
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Part: 3 of 3

## Supported Scope Fields for Creating AppSec Policies

Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied. This table defines the available fields for building policy scopes that target specific assets.

**Application Business Criticality**
- Field Name (SEARCH_FIELD): application_business_criticality
- Data Type (DATA_TYPE): ENUM
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): CRITICAL, HIGH, MEDIUM, LOW
- Description: The criticality level of the application.
- Relevant Finding Types: All

**Application Business Owner**
- Field Name (SEARCH_FIELD): application_business_owner
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The owner's identifier for the business application.
- Relevant Finding Types: All

**Application Business Unit**
- Field Name (SEARCH_FIELD): application_business_unit
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The business unit of the business application.
- Relevant Finding Types: All

**Asset Type**
- Field Name (SEARCH_FIELD): asset_type_name
- Data Type (DATA_TYPE): ENUM
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): BUILD_IMAGE, BUSINESS_APPLICATION, CIRCLE_CI_REPOSITORY, CORTEX_CLI_REPOSITORY, GITHUB_ACTIONS_REPOSITORY, GITHUB_ENTERPRISE_REPOSITORY, GITHUB_REPOSITORY, GITLAB_REPOSITORY, GITLAB_SELF_MANAGED_REPOSITORY, GOOGLE_CLOUD_REPOSITORY, HCP_TFC_RUN_TASKS_REPOSITORY, HCP_TFE_RUN_TASKS_REPOSITORY, JENKINS_REPOSITORY, REGISTRY_IMAGE
- Description: The type of asset being evaluated, such as a repository, build image, or registry image.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Asset Type**
- Field Name (SEARCH_FIELD): asset_type_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The type of asset being evaluated, specified as a free-text string.
- Relevant Finding Types: CICD_RISKS

**Business Application Names**
- Field Name (SEARCH_FIELD): business_application_names
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, NIS_EMPTY
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Filter by the names of the business applications.
- Relevant Finding Types: All

**Category**
- Field Name (SEARCH_FIELD): category
- Data Type (DATA_TYPE): ENUM
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): APPLICATION, REPOSITORY, VCS_ORGANIZATION, CICD_INSTANCE, CICD_PIPELINE, GITHUB_USER, GITHUB_ENTERPRISE_USER, GITLAB_USER, GITLAB_SELF_MANAGED_USER, AZURE_REPOS_USER, BITBUCKET_USER, BITBUCKET_DATACENTER_USER
- Description: The asset type categories to include.
- Relevant Finding Types: All

**CI/CD Instance Id**
- Field Name (SEARCH_FIELD): cicd_instance_id
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The unique identifier of the CI/CD instance
- Relevant Finding Types: CICD_RISKS

**CI/CD Instance Name**
- Field Name (SEARCH_FIELD): cicd_instance_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The name of the CI/CD instance.
- Relevant Finding Types: CICD_RISKS

**CI/CD Pipeline Id**
- Field Name (SEARCH_FIELD): cicd_pipeline_id
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The unique identifier of the CI/CD pipeline
- Relevant Finding Types: CICD_RISKS

**CI/CD Pipeline Name**
- Field Name (SEARCH_FIELD): cicd_pipeline_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The name of the CI/CD pipeline
- Relevant Finding Types: CICD_RISKS

**Cloud Account**
- Field Name (SEARCH_FIELD): cloud_account
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: EQ, NEQ, CONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Filter by the cloud account names
- Relevant Finding Types: DRIFT

**Cloud Region**
- Field Name (SEARCH_FIELD): cloud_region
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: EQ, NEQ, CONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Filter by the cloud region
- Relevant Finding Types: DRIFT

**Has Deployed Assets**
- Field Name (SEARCH_FIELD): has_deployed_assets
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): true, false
- Description: Whether the repository has any deployed components.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE, DRIFT

**Has deployed assets with Access to sensitive data**
- Field Name (SEARCH_FIELD): has_access_sensitive_data
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): true, false
- Description: Whether deployed assets have access to sensitive data stores.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE, DRIFT

**Has deployed assets with privileged capabilities**
- Field Name (SEARCH_FIELD): has_leverage_privileged_capabilities
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): true, false
- Description: Whether deployed assets have privileged execution capabilities.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE, DRIFT

**Has Internet-exposed deployed assets**
- Field Name (SEARCH_FIELD): has_internet_exposed
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): true, false
- Description: Whether the deployed components are exposed to the internet.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE, DRIFT

**Image Architecture**
- Field Name (SEARCH_FIELD): image_architecture
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The CPU architecture of the container image
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Image Names**
- Field Name (SEARCH_FIELD): image_names
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Filter by the names of Registry images
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Is Public Repository**
- Field Name (SEARCH_FIELD): is_public_repository
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): true, false
- Description: Whether the repository is public.
- Relevant Finding Types: All

**Organization URL**
- Field Name (SEARCH_FIELD): organization_url
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The URL of the version control system (VCS) organization or group
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Repository Organization**
- Field Name (SEARCH_FIELD): repository_organization
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The VCS organization or group that owns the repository.
- Relevant Finding Types: CICD_RISKS

**Provider**
- Field Name (SEARCH_FIELD): repository_provider
- Data Type (DATA_TYPE): ENUM
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): ACTIVE_DIRECTORY, AKAMAI, ALIBABA_CLOUD, ATT, AWS, AWS_CLOUD, AWS_CODE_BUILD, AWS_CODE_COMMIT, AZURE, AZURE_CLOUD, AZURE_DEVOPS, AZURE_PIPELINES, AZURE_REPOS, BITBUCKET, BITBUCKET_DATACENTER, CHARTER_COMMUNICATIONS, CHECKMARX, CIRCLE_CI, CLOUDFLARE, CORTEX_CLI, DATABRICKS, DOCKER, DOCKER_HUB, FASTLY, GCP, GCP_CLOUD, GITHUB, GITHUB_ACTIONS, GITHUB_ENTERPRISE, GITLAB, GITLAB_CI, GITLAB_CONTAINER_REGISTRY, GITLAB_SELF_MANAGED, HARBOR, HCP_TFC_RUN_TASKS, HCP_TFE_RUN_TASKS, IBM_CLOUD, INCAPSULA, JENKINS, JFROG_ARTIFACTORY, MICROSOFT_OFFICE_365, OCI, OCI_CLOUD, OKTA, ON_PREM, ORACLE, OTHER, PANW, RACKSPACE, SEMGREP, SNOWFLAKE, SNYK, SONARQUBE, SONATYPE, VERACODE
- Description: The infrastructure or code hosting provider.
- Relevant Finding Types: All

**Repository Id**
- Field Name (SEARCH_FIELD): repository_id
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The unique ID of the repository.
- Relevant Finding Types: All

**Repository labels**
- Field Name (SEARCH_FIELD): repository_labels
- Data Type (DATA_TYPE): ENUM
- Allowed (SEARCH_TYPE) Values: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS
- Possible search values (SEARCH_VALUE): ARCHIVED, PRIVATE, PUBLIC
- Description: Whether the repository labels are public, private, or archived.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Repository Name**
- Field Name (SEARCH_FIELD): repository_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The name of the code repository.
- Relevant Finding Types: All

**Source Branch**
- Field Name (SEARCH_FIELD): source_branch
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Name of the source branch in the repository.
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE

**Tags**
- Field Name (SEARCH_FIELD): asset_tags
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, NOT_WILDCARD
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Custom tags assigned to the asset
- Relevant Finding Types: IAC_MISCONFIGURATION, SECRETS, VULNERABILITY, LICENSES, OPERATIONAL_RISK, CODE_WEAKNESS, MALWARE, CICD_RISKS

**VCS Collaborator Email**
- Field Name (SEARCH_FIELD): collaborator_email
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The email address of the VCS collaborator.
- Relevant Finding Types: CICD_RISKS

**VCS Collaborator Last Observed**
- Field Name (SEARCH_FIELD): collaborator_inactive_days
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: EQ, NEQ, LTE, GTE
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The number of days since the VCS collaborator was last active.
- Relevant Finding Types: CICD_RISKS

**VCS Collaborator MFA Enabled**
- Field Name (SEARCH_FIELD): collaborator_mfa_enabled
- Data Type (DATA_TYPE): BOOLEAN
- Allowed (SEARCH_TYPE) Values: EQ, NEQ
- Possible search values (SEARCH_VALUE): TRUE, FALSE
- Description: Whether the VCS collaborator has multi-factor authentication (MFA) enabled on their account.
- Relevant Finding Types: CICD_RISKS

**VCS Collaborator Name**
- Field Name (SEARCH_FIELD): collaborator_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: Name of the VCS collaborator.
- Relevant Finding Types: CICD_RISKS

**VCS Organization Name**
- Field Name (SEARCH_FIELD): repository_organization_name
- Data Type (DATA_TYPE): STRING
- Allowed (SEARCH_TYPE) Values: WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS
- Possible search values (SEARCH_VALUE): (No predefined list)
- Description: The name of the VCS organization that owns the repository.
- Relevant Finding Types: CICD_RISKS

**Asset Tags (XDM)**
- Field Name (SEARCH_FIELD): xdm__asset__tags
- Data Type (DATA_TYPE): JSON
- Allowed (SEARCH_TYPE) Values: JSON_WILDCARD, JSON_WILDCARD_NOT
- Possible search values (SEARCH_VALUE): JSON key-value (for example, {"key": "Env", "value": "AWS"})
- Description: Tags on the asset, matched as a key-value pair.
- Relevant Finding Types: All
