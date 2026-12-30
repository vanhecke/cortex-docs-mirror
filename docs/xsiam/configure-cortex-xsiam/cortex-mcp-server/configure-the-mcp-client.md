# Configure the MCP client

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex MCP server > Configure the MCP client
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-mcp-server/configure-the-mcp-client
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/cortex-mcp-server/configure-the-mcp-client
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/cortex-mcp-server/configure-the-mcp-client
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-mcp-server/configure-the-mcp-client
Applies to: Cortex XSIAM, Cortex Cloud, Cortex AgentiX
Products: cortex-xsiam, configuration
Summary: Configure a local MCP client to connect to the Cortex XSIAM MCP Server using Docker or a Poetry virtual environment.

After you have downloaded and installed the Cortex MCP server, you need to configure your local MCP client to communicate with the Cortex MCP server. The instructions below use Claude Desktop, but any MCP client can be used.

1.  In the Claude Desktop app, navigate to **Settings** → **Developer** → **Edit Config**. The configuration file opens in your default text editor.

    For reference, the file is located at:

    * macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
    * Windows: `%APPDATA%\Claude\claude_desktop_config.json`
2.  Add the `mcpServers` configuration to the file. The examples below are provided for container (Docker) and local client (Poetry virtual environment). The exact details of your `mcpServers` configuration depend on your specific installation.

    **Docker Container**

    ```programlisting
    {
      "mcpServers": {
        "Cortex MCP Server": {
          "command": "docker",
          "args": [
            "run",
            "--env-file",
            "/path/to/.env",
            "-i",
            "--rm",
            "cortex-mcp"
          ]
        }
      }
    }
    ```

    **Poetry virtual environment**

    ```programlisting
    {
      "mcpServers": {
        "Cortex MCP Server": {
          "command": "python",
          "args": [
            "/path/to/cortex-mcp/src/main.py"
          ],
           "env": {
              "CORTEX_MCP_PAPI_URL": "https://api.cortex.example.com",
              "CORTEX_MCP_PAPI_AUTH_HEADER": "<your_api_key>", 
              "CORTEX_MCP_PAPI_AUTH_ID": "<your_api_key_id",
              "MCP_TRANSPORT": "stdio/streamable-http"
       }
        }
      }
    }
    ```
3. Save the changes to the configuration file and restart Claude Desktop for the changes to take effect.
4. Verify the connection to the Cortex MCP server. You should see the Cortex MCP server running in the Developer settings and a hammer icon may appear in the input box, indicating the MCP tools are available.
