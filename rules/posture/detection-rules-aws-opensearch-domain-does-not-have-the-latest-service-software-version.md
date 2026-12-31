# AWS OpenSearch domain does not have the latest service software version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000893
FType: AWS OpenSearch domain does not have the latest service software version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-domain-does-not-have-the-latest-service-software-version

## Description

Outdated Amazon OpenSearch Service domain software exposes the domain to known vulnerabilities and potential exploits. Failing to update increases the risk of successful attacks, data breaches, and service disruptions. Amazon OpenSearch Service domains should always run the latest service software version. Using outdated software means the domain lacks critical security patches and performance improvements. Attackers could leverage these known vulnerabilities to gain unauthorized access, compromise data confidentiality, or disrupt service availability. The impact of this misconfiguration includes potential data breaches, denial-of-service attacks, and compliance violations. Maintaining the latest software version is crucial for minimizing security risks, ensuring optimal performance, and maintaining compliance with industry best practices and regulations. Regularly check for and apply available updates. Schedule updates during off-peak hours to minimize service interruption. Utilize automated update mechanisms whenever possible to streamline the update process and ensure timely patching.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: To request a service software update for an Amazon OpenSearch Service, perform the following actions: Sign in to the AWS Management Console Select the region from the dropdown in the top right corner where the alert is generated In the Navigation Panel on the left, under 'Analytics', select 'Amazon OpenSearch Service' Select the reported domain name Under 'Actions', under 'Service software update', click on 'Update' and select one of the following options: Apply update now - Immediately schedules the action to happen in the current hour if there's capacity available. If capacity isn't available, we provide other available time slots to choose from Schedule it in off-peak window - Only available if the off-peak window is enabled for the domain. Schedules the update to take place during the domain's configured off-peak window. There's no guarantee that the update will happen during the next immediate window. Depending on capacity, it might happen in subsequent days Schedule for specific date and time - Schedules the update to take place at a specific date and time. If the time that you specify is unavailable for capacity reasons, you can select a different time slot Choose 'Confirm'
