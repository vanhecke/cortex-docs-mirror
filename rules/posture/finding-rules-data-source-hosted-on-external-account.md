# Data Source Hosted on External Account
Sev: Medium
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
FID: 110000019
FType: Data source hosted on external account
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/data-source-hosted-on-external-account

## Description

A connected data source is owned by an account outside the organization. This introduces supply chain risk due to limited visibility into the external account's security controls. External data sources may introduce inaccuracies, malicious payloads, or unauthorized content, compromising the integrity and trustworthiness of the AI application's outputs.
