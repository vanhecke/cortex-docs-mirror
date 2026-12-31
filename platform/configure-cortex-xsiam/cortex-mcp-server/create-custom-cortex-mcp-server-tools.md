# Create custom Cortex MCP server tools
> Create custom Cortex MCP Server tools with OpenAPI or Python to extend Cortex investigations, case management, and issue workflows.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: configuration
src: cortex-xsiam/configure-cortex-xsiam/cortex-mcp-server/create-custom-cortex-mcp-server-tools, cortex-xdr/configure-cortex-xdr/configure-and-deploy-cortex-xdr/cortex-mcp-server/create-custom-cortex-mcp-server-tools, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/cortex-mcp-server/create-custom-cortex-mcp-server-tools, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/cortex-mcp-server/create-custom-cortex-mcp-server-tools, cortex-agentix/configure-cortex-agentix/cortex-mcp-server/create-custom-cortex-mcp-server-tools

You can build your own tools using OpenAPI or Python to manage cases, handle issues, and conduct investigations. More detailed information can be found in the README file located in the `src/usecase` directory. Tools are based on Cortex API endpoints.

[only XSIAM XDR]

To view the Cortex API documentation, see [Cortex APIs](../../../api/readme.md).

[/only]

[only CLOUD-PM CLOUD-RT]

To view the Cortex API documentation, see Cortex APIs.

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

Any new or updated components provided by Cortex are automatically downloaded into the builtin\_components folder. During each update, the folder is fully replaced and all existing contents are recreated. Do not add custom tools to this directory, as it is managed entirely by Cortex and is overwritten at every update.

[/only]

[only AGENTIX]

**Note:**
Any new or updated components provided by Cortex are automatically downloaded into the remote\_components folder. During each update, the folder is fully replaced and all existing contents are recreated. Do not add custom tools to this directory, as it is managed entirely by Cortex and is overwritten at every update.

[/only]

[only XSIAM AGENTIX]

### **Create custom Cortex MCP server tools with OpenAPI**

[/only]

[only CLOUD-PM CLOUD-RT]

**OpenAPI**

[/only]

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

You can create an OpenAPI specification for a specific API endpoint.

[/only]

[only XSIAM]

1. Create a YAML file in the `/custom_components/openapi` directory with the name of the MCP component. For example: `custom_cortex_component.yaml`.
2. Base your custom OpenAPI component on the Cortex API documentation structure for a specific endpoint. We recommend viewing the built-in tools, located at `/builtin_components/openapi`, as a reference.
3. After you define the OpenAPI specification, the Cortex MCP server collects it automatically, and it is ready for use.
4. Test your new MCP component by running the Cortex MCP server and writing a prompt that uses your new component.

### **Create custom Cortex MCP server tools with Python**

[/only]

[only XDR]

**Note:**
Any new or updated components provided by Cortex are automatically downloaded into the builtin\_components folder. During each update, the folder is fully replaced and all existing contents are recreated. Do not add custom tools to this directory, as it is managed entirely by Cortex and is overwritten at every update.

### Create an OpenAPI tool

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

1. Create a YAML file in the `/custom_components/openapi` directory with the name of the MCP component. For example: `custom_cortex_component.yaml`.
2. Base your custom OpenAPI component on the Cortex API documentation structure for a specific endpoint. We recommend viewing the built-in tools, located at `/builtin_components/openapi`, as a reference.
3. After you define the OpenAPI specification, the Cortex MCP server collects it automatically and it is ready for use.
4. Test your new MCP component by running the Cortex MCP server and writing a prompt that uses your new component.

[/only]

[only XDR]

### Create a Python tool

[/only]

[only CLOUD-PM CLOUD-RT]

**Python**

[/only]

[only AGENTIX]

### **Create custom Cortex MCP server tools with Python**

[/only]

We recommend using Python for more complex MCP components that require custom logic. MCP components in Python are defined in a module.

[only XSIAM]

1. Create a new Python file in the `/custom_components` directory.
2. Define a class that inherits from the `BaseModule` class with the required methods. We recommend viewing the built-in modules, located at `/builtin_components`, as a reference.
3. After you define a class, the Cortex MCP server collects it automatically and it is ready for use.
4. Test your new MCP component by adding an end-to-end test in the `tests/e2e` directory, or run the MCP server and write a prompt that uses your new component.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

1. Create a new Python file in the `/custom_components` directory.
2. Define a class that inherits from the `BaseModule` class with the required methods. We recommend viewing the built-in modules, located at `/builtin_components`, as a reference.
3. After you define a class, the Cortex MCP server collects it automatically and it is ready for use.
4. Test your new MCP component by adding an end-to-end test in the `tests/e2e` directory or run the MCP server and write a prompt that uses your new component.

[/only]
