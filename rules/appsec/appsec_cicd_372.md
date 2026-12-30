# Non-Containerized MCP Server is detected in IDE

ID: appsec/appsec_cicd_372
Severity: High
Tags: cortex-cloud, appsec

An MCP Server configured in a developer's IDE runs directly on the developer's host machine (via npx, node, python, or uvx) without container isolation. If compromised, the server has full access to the developer's file system, environment variables, network, credentials, and potentially the corporate network.
