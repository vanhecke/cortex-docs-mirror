# Vertex AI index endpoint is public misconfiguration detected in code

ID: appsec/appsec2_gcp_34
Severity: Medium
Tags: cortex-cloud, appsec

This rule evaluates whether the Vertex AI index endpoint is set to private in Google Cloud Platform. If it is not private, it means that the endpoint could be exposed to the public, potentially disclosing sensitive information and opening up avenues for undesired changes to be made. This could lead to security vulnerabilities, such as data breaches or unauthorized access. Thus, ensuring that the Vertex AI index endpoint is private enhances the security of the system.

## Response

Resource: google_vertex_ai_index_endpoint Arguments: public_endpoint_enabled To fix this issue, set public_endpoint_enabled to false or do not include this parameter. resource "google_vertex_ai_index_endpoint" "default" { ... - public_endpoint_enabled = true }
