# Components

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Components
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/components
Products: cortex-xsiam
Summary: Cortex XSIAM integration and script components, metadata, and file requirements.
Cortex XSIAM stores integrations and scripts in YAML files. These files include required metadata, code, images, and other artifacts. Together, they form a Unified YAML file.

The content repository stores Python and PowerShell integrations and scripts in directories. In this structure, YAML files contain metadata only. Code and artifacts are stored in separate files. This structure is required for linting and unit testing.

When you export an integration or script from Cortex XSIAM with `demisto-sdk download`, Cortex XSIAM automatically separates the Unified YAML file into its components. Other components, such as playbooks, issue fields, and layouts, are exported unchanged to their respective folders.

When you import an integration or script with `demisto-sdk upload`, Cortex XSIAM automatically assembles the directory files into a Unified YAML file.

Content developers usually work with the directory structure rather than the Unified YAML file.
