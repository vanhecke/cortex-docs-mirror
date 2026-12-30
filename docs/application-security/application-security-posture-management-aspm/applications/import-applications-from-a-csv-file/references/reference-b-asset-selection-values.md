# Reference B: Asset selection values

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Import applications from a CSV file > References > Reference B: Asset selection values
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/references/reference-b-asset-selection-values
Products: cortex-cloud, appsec
Summary: Valid section, filterType, and provider combinations and criteria value formats.
This appendix lists the valid combinations of section, filterType, and provider, and the required format of each criteria value.

Every application must define exactly one asset selection filter, composed of a section, a filterType, a provider, and one or more criteriaValues. The three structural columns must form a valid combination; an invalid combination fails the row with INVALID_COMBINATION.

#### Valid combinations by section

| section | Valid filterType values | Valid provider values |
| --- | --- | --- |
| code | REPOSITORY, ORGANIZATION | GITHUB, GITLAB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT |
| run | K8S_CLUSTER, K8S_NAMESPACE, ACCOUNT, VPC, RESOURCE_TAG | AWS, GCP, AZURE |

Each filter type is valid in one section only. ORGANIZATION is a code filter type and fails with INVALID_COMBINATION in the run section.

Note: The CSV template exercises GITHUB, GITLAB, AWS, AZURE, and GCP. The template does not exercise BITBUCKET, AZURE_REPOS, or AWS_CODE_COMMIT. Confirm those three wire values against a tenant before building a file generator that depends on them.

#### Criteria value format by filter type

| filterType | Required format | Example | Validation failure code |
| --- | --- | --- | --- |
| REPOSITORY | An http or https URL | https://gitlab.com/acme/data-pipeline | INVALID_URL |
| ORGANIZATION | An http or https URL | https://github.com/acme-corp | INVALID_URL |
| K8S_NAMESPACE | cluster::namespace | gke-ml-prod::training | INVALID_CRITERIA_VALUE |
| RESOURCE_TAG | key\~!\~value | env\~!\~production | INVALID_CRITERIA_VALUE |
| K8S_CLUSTER | A plain, non-empty identifier | aks-prod-eastus | INVALID_CRITERIA_VALUE |
| ACCOUNT | A plain, non-empty identifier | 123456789012 | INVALID_CRITERIA_VALUE |
| VPC | A plain, non-empty identifier | vpc-0a1b2c3d | INVALID_CRITERIA_VALUE |

IMPORTANT: The paired formats use different delimiters, and neither delimiter is translated from a simpler form. Kubernetes namespace values require a double colon (cluster::namespace), and resource tag values require the three-character sequence `~!~ (key~!~value)`. Write these delimiters literally in the CSV cell. This differs from the tags column, which uses a single colon and is converted internally.

Repository URLs are resolved to internal asset identifiers, both to match rows against existing applications and during creation. Supply the URL, not an asset identifier. The URL must match the discovered repository's URL exactly.
