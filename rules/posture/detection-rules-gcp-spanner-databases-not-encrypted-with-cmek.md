# GCP Spanner Databases not encrypted with CMEK
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SPANNER_DATABASE
Clouds: GCP
FID: 60001529
FType: GCP Spanner Databases not encrypted with CMEK
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-spanner-databases-not-encrypted-with-cmek

## Description

GCP Spanner databases lacking Customer-Managed Encryption Keys (CMEK) represent a significant security misconfiguration, as sensitive data is encrypted using platform-managed keys instead of customer-controlled ones, reducing organizational control over data protection. GCP Spanner databases often store critical business information, and their encryption settings are paramount for data security. When databases are not configured with CMEK, the data relies on default platform-managed keys. This configuration limits customer oversight and control over the encryption key lifecycle. An attacker gaining unauthorized access to the underlying encryption infrastructure or exploiting a security incident involving the platform's key management system could potentially expose data, as the customer has no direct key revocation capability without CMEK. The impact of this misconfiguration could be severe, including unauthorized data exposure, regulatory non-compliance, and significant reputational damage. Employing CMEK ensures organizations maintain exclusive control over the cryptographic keys used to encrypt their Spanner data. This practice is essential for enhancing data governance, meeting stringent industry compliance standards, and providing an additional layer of security by separating key management from the cloud provider's default offerings. To mitigate this risk, it is strongly recommended to configure all Spanner databases to utilize Customer-Managed Encryption Keys (CMEK). This involves creating and managing encryption keys within a dedicated key management service and then associating these keys with your Spanner database instances. Implementing CMEK ensures data is encrypted using keys exclusively controlled by the organization, providing enhanced security and compliance over sensitive data stored within Spanner.

## Remediation

Encryption configuration can only be updated during spanner database creation. Follow the below steps to create a new spanner database with a customer-managed encryption key: Sign in to the Google Cloud Management Console. Navigate to the Cloud Spanner page Under instances, select the instance under which the reported database exists Under databases, select the 'CREATE DATABASE' option Under the create database page, under the 'SHOW ENCRYPTION OPTIONS' section, select 'Cloud KMS Key' Select the KMS key you prefer Click on 'CREATE'. Note: It is recommended to migrate data from an old database to a new database created.
