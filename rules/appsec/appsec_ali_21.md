# Alibaba Cloud API Gateway API Protocol does not use HTTPS misconfiguration detected in code

ID: appsec/appsec_ali_21
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that Alibaba Cloud API Gateway APIs are configured to only accept HTTPS traffic. HTTPS ensures that communications between the clients and the API Gateway are securely encrypted, protecting against potential eavesdropping and man-in-the-middle attacks. Failing to enforce HTTPS can result in sensitive data being transmitted over unsecure connections, making it vulnerable to interception and tampering.

## Response

Resource: alicloud_api_gateway_api Attribute: request_config.protocol To mitigate this issue, ensure that the protocol attribute in the request_config block of the alicloud_api_gateway_api resource is set to HTTPS. Example: resource "alicloud_api_gateway_api" "example" { ... request_config { ... + protocol = "HTTPS" } }
