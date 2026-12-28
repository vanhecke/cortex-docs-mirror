---
description: >-
  Valid section, filterType, and provider combinations and criteria value
  formats.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Asset selection values

This appendix lists the valid combinations of section, filterType, and provider, and the required format of each criteria value.

Every application must define exactly one asset selection filter, composed of a section, a filterType, a provider, and one or more criteriaValues. The three structural columns must form a valid combination; an invalid combination fails the row with INVALID\_COMBINATION.

#### Valid combinations by section

| section | Valid filterType values                                   | Valid provider values                                      |
| ------- | --------------------------------------------------------- | ---------------------------------------------------------- |
| code    | REPOSITORY, ORGANIZATION                                  | GITHUB, GITLAB, BITBUCKET, AZURE\_REPOS, AWS\_CODE\_COMMIT |
| run     | K8S\_CLUSTER, K8S\_NAMESPACE, ACCOUNT, VPC, RESOURCE\_TAG | AWS, GCP, AZURE                                            |

Each filter type is valid in one section only. ORGANIZATION is a code filter type and fails with INVALID\_COMBINATION in the run section.

Note: The CSV template exercises GITHUB, GITLAB, AWS, AZURE, and GCP. The template does not exercise BITBUCKET, AZURE\_REPOS, or AWS\_CODE\_COMMIT. Confirm those three wire values against a tenant before building a file generator that depends on them.

#### Criteria value format by filter type

| filterType     | Required format               | Example                               | Validation failure code  |
| -------------- | ----------------------------- | ------------------------------------- | ------------------------ |
| REPOSITORY     | An http or https URL          | https://gitlab.com/acme/data-pipeline | INVALID\_URL             |
| ORGANIZATION   | An http or https URL          | https://github.com/acme-corp          | INVALID\_URL             |
| K8S\_NAMESPACE | cluster::namespace            | gke-ml-prod::training                 | INVALID\_CRITERIA\_VALUE |
| RESOURCE\_TAG  | key\~!\~value                 | env\~!\~production                    | INVALID\_CRITERIA\_VALUE |
| K8S\_CLUSTER   | A plain, non-empty identifier | aks-prod-eastus                       | INVALID\_CRITERIA\_VALUE |
| ACCOUNT        | A plain, non-empty identifier | 123456789012                          | INVALID\_CRITERIA\_VALUE |
| VPC            | A plain, non-empty identifier | vpc-0a1b2c3d                          | INVALID\_CRITERIA\_VALUE |

IMPORTANT: The paired formats use different delimiters, and neither delimiter is translated from a simpler form. Kubernetes namespace values require a double colon (cluster::namespace), and resource tag values require the three-character sequence `~!~ (key~!~value)`. Write these delimiters literally in the CSV cell. This differs from the tags column, which uses a single colon and is converted internally.

Repository URLs are resolved to internal asset identifiers, both to match rows against existing applications and during creation. Supply the URL, not an asset identifier. The URL must match the discovered repository's URL exactly.

<br>
