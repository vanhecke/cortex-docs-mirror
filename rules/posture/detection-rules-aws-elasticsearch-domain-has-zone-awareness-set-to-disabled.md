# AWS Elasticsearch domain has Zone Awareness set to disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000131
FType: AWS Elasticsearch domain has Zone Awareness set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-has-zone-awareness-set-to-disabled

## Description

AWS Elasticsearch domains with Zone Awareness disabled are susceptible to data loss and service disruptions. Disabling this feature concentrates all data nodes within a single Availability Zone, creating a single point of failure. AWS Elasticsearch relies on Zone Awareness for high availability and disaster recovery. Disabling this setting removes the redundancy provided by distributing data across multiple Availability Zones. A single AZ failure could lead to complete data loss or significant service unavailability, potentially impacting applications dependent on the Elasticsearch domain. Attackers could exploit this misconfiguration to cause denial-of-service (DoS) conditions. The impact of this misconfiguration includes data loss, application downtime, and potential business disruption. Maintaining high availability and data redundancy is crucial for mission-critical applications. Enabling Zone Awareness mitigates the risk of data loss or significant service disruptions caused by AZ failures. To remediate this, enable Zone Awareness for all Elasticsearch domains. This ensures data replication across multiple Availability Zones, preventing data loss and improving overall resilience. Regularly review and monitor the configuration of your Elasticsearch domains to ensure Zone Awareness remains enabled.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: To enable Zone Awareness feature on existing Elasticsearch, following CLI can be used: aws es update-elasticsearch-domain-config --domain-name <DOMAINNAME> --region <REGION> --elasticsearch-cluster-config ZoneAwarenessEnabled=true, ZoneAwarenessConfig={AvailabilityZoneCount=<COUNT>} For more refer: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-managedomains-multiaz.html
