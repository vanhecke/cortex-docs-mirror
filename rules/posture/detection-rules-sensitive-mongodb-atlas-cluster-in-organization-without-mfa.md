# Sensitive MongoDB Atlas Cluster in Organization Without MFA
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: MONGODB_ATLAS_CLUSTER
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-mongodb-atlas-cluster-in-organization-without-mfa

## Description

This rule detects data assets that store sensitive data inside a MongoDB Atlas organization that does not require multi-factor authentication. When MFA is optional, any member's password becomes a single point of failure, and a phished or reused credential is enough for an attacker to reach every project and cluster in the organization. Requiring MFA is a baseline control for accounts that can access regulated data.

## Remediation

Manual steps: MongoDB Atlas Cluster - Require Multi-Factor Authentication for the MongoDB Atlas Organization: Sign in to MongoDB Atlas as an Organization Owner and select the organization {entity}. Navigate to Settings in the organization menu. Turn on Require Multi-Factor Authentication and save the change. Notify the organization members so that they enroll a second factor, and confirm that every member has completed enrollment. If the organization authenticates through a federated identity provider, enforce MFA in that provider instead. MongoDB Atlas Cluster - Remove Sensitive Data from the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. Open the cluster and click Browse Collections to review the databases and collections it stores. Identify the collections that hold sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete, redact, or mask the sensitive documents, or drop the collection entirely if it is no longer needed.
