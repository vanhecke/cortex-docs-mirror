# OCI Data Catalog configured with overly permissive network access misconfiguration detected in code
RuleID: APPSEC_OCI_23
Sev: HIGH
Cat: Networking
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-oci-23

## Impact

This rule identifies Data Catalogs configured with overly permissive network access. The OCI Data Catalog service provides a centralized repository to manage and govern data assets, including their metadata. When network access settings are too permissive, it can expose sensitive metadata to unauthorized users or malicious actors, potentially leading to data breaches and compliance issues. As a best practice, it is recommended to configure the Data catalog with private endpoints; so that the Data catalog is accessible only to restricted entities.

## How to Fix

Ensure that your OCI Data Catalog is configured with a private endpoint to restrict network access. This will help prevent overly permissive access to the data catalog service. In this example, you should configure a private endpoint for the oci_data_catalog resource using Terraform. resource "oci_datacatalog_catalog" "example" { ... + attached_catalog_private_endpoints = [oci_datacatalog_catalog_private_endpoint.example_private_endpoint.id] }
