# Sensitive MongoDB Atlas Cluster in Organization Without API Access List
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: MONGODB_ATLAS_CLUSTER
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-mongodb-atlas-cluster-in-organization-without-api-access-list

## Description

This rule detects data assets that store sensitive data inside a MongoDB Atlas organization that does not require an IP access list for programmatic API keys. Without this requirement an API key can be used from any network location, so a key that leaks through source control, a build log, or a compromised workstation can be replayed by an attacker from anywhere on the internet. Restricting API keys to known source addresses limits the blast radius of a leaked credential.

## Remediation

Manual steps: MongoDB Atlas Cluster - Require an IP Access List for API Keys in the MongoDB Atlas Organization: Sign in to MongoDB Atlas as an Organization Owner and select the organization {entity}. Navigate to Access Manager > API Keys and add the required source addresses or CIDR ranges to the access list of every existing API key, so that automation does not break when enforcement is turned on. Navigate to Settings in the organization menu and turn on Require IP Access List for the Atlas Administration API, then save the change. Verify that your automation and CI/CD pipelines still authenticate successfully, and remove any API key that is no longer in use. MongoDB Atlas Cluster - Remove Sensitive Data from the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. Open the cluster and click Browse Collections to review the databases and collections it stores. Identify the collections that hold sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete, redact, or mask the sensitive documents, or drop the collection entirely if it is no longer needed.
