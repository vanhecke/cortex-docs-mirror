# Supported assets in Cortex Data Security

Path: Cortex Data Security Documentation > Data Security > Supported assets in Cortex Data Security
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-security/supported-assets-in-cortex-data-security
Products: cortex-data-security
Cortex Data Security helps you discover, classify, protect, and govern your data across multi-cloud environments. With Cortex Data Security, you can reduce data misuse, achieve compliance, and prevent ransomware attacks and data breaches.

Cortex Data Security offers data classification for the following assets and services:

**AWS**

* **Storage:** Amazon Simple Storage Service (S3), Amazon EBS volumes
* **Databases:** Amazon Aurora (provisioned), RDS (MySQL, MariaDB Server, PostgreSQL, Amazon RDS instance and cluster snapshots), Amazon DynamoDB, Amazon Redshift
* **Self-Managed Databases:**
  * MongoDB
  * MySQL
  * SQL Server
  * PostgreSQL
  * MariaDB Server

**Azure**

* **Storage:** Azure Blob Storage, Azure Managed Disks
* **Databases:** Azure SQL, Azure Cosmos DB, Azure SQL Managed Instance
* **Self-Managed Databases (outpost scan only):**
  * MongoDB
  * MySQL
  * SQL Server
  * PostgreSQL
  * MariaDB

> **Note:** **Note:** CMK (customer-managed key) in SQL Server is only supported in outpost mode.

**GCP**

* **Storage:** Cloud Storage, Persistent Disks
* **Databases:** Cloud SQL (MySQL, PostgreSQL, SQL Server), Bigtable
* **Analytics:** BigQuery
* **Self-Managed Databases:**
  * MongoDB
  * MySQL
  * SQL Server
  * PostgreSQL
  * MariaDB

**OCI (Oracle Cloud Infrastructure)**

* **Storage:** OCI Object Storage

**Databricks**

* Account
* Workspace
* Metastore
* Catalog (Database)

**Snowflake**

* Account
* Stage
* Database

**MongoDB Atlas**

* Organization
* Project
* Cluster
* Databse

**Microsoft Office 365**

* Microsoft Document Library
* Microsoft OneDrive
* Microsoft SharePoint Site

**Google Workspace**

* Google Personal Drive
* Google Shared Drive

**Microsoft Teams**

* Microsoft Teams Personal Workspace
* Microsoft Teams Workspace

**Anthropic Claude**

* Claude Personal Workspace
* Claude Project

**Salesforce**

* Salesforce User Storage
* Knowledge Base
* Chatter Messages

**On-Premises**

* **Databases**
  * MySQL
  * PostgreSQL
* **File Shares**
  * SMB
  * NFS

> **Note:** **Note:** The list above refers to only data classification; however, Cortex Data Security discovers and monitors all cloud assets and services for usage and misconfigurations.

> **Note:** **Note:** For information about configuring data classification asset types, see [How to configure the scanning settings for supported services](../onboard-and-configure/post-onboarding/how-to-configure-the-scanning-settings-for-supported-services.md).

To view and work with the data assets discovered in your environment, see [Data Inventory](../inventory-and-monitoring/asset-management/data-inventory.md).
