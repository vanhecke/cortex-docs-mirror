# Python implementation

Path: MCP Integration Contributor Guide > Python implementation
Source: https://cortex-docs.paloaltonetworks.com/mcp-integration-contributor-guide/python-implementation
Products: cortex-xsiam, cortex-xdr, cortex-agentix
Your MCP integration's main function should do the following:

* Create an MCPApiModule Client instance with the vendor’s MCP server URL and authentication details.
* Route commands to the appropriate handler.
* Use MCPApiModule for all MCP operations.
* Handle errors using `extract_root_error_message()` and `return_error()`.
* Always close the client connection in a finally block.

#### Key principles [](#uuid-b647b6c1-20ed-69f1-cb8c-2d2e41ba00e1_bridgehead-id235585281118072)

* Use hard-coded vendor-specific values (server URL, auth type, command prefix, server name) as constants.
* Extract only user-configurable parameters from `demisto.params()`, including tokens, credentials, and custom headers.
* Use BaseException in error handling to catch async exception groups.
* Mark the main function with `# pragma: no cover`.

For a simple token-based example, see `Packs/GitHubMCP/Integrations/GitHubMCP/GitHubMCP.py` . For a multi-auth example, see `Packs/GenericMCP/Integrations/GenericMCP/GenericMCP.py`
