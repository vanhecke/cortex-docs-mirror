# Non-Containerized MCP Server is detected in an SCM Repository

ID: appsec/appsec_cicd_358
Severity: High
Tags: cortex-cloud, appsec

An MCP Server is configured to run directly on the developer's host machine (via npx, node, python, or uvx) without container isolation. If compromised, the server has full access to the user's file system, environment variables, network, and credentials.
