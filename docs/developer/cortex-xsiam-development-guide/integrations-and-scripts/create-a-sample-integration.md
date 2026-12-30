# Create a sample integration

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Create a sample integration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/create-a-sample-integration
Products: cortex-xsiam
Summary: Create a sample integration for Cortex XSIAM.
You can create an integration in Cortex XSIAM from a template, or by importing an integration YAML file that you created elsewhere, for example in Visual Studio Code with the Cortex XSOAR extension or with demisto-sdk. After you import a file, you can configure an instance of the integration on the **Data Sources** page, or edit the integration in the Cortex XSIAM IDE.

This example creates the integration from a template and uses the Cortex XSIAM IDE, which includes Script Helper (a library of common server functions) and a graphical interface for editing integration settings, commands, and arguments.

### Use CommonServerPython and CommonServerUserPython

[CommonServerPython (CSP)](https://xsoar.pan.dev/docs/reference/api/common-server-python) and [CommonServerUserPython (CSUP)](https://xsoar.pan.dev/docs/reference/scripts/common-server-user-python) are implicitly imported at the start of every Python script in Cortex XSIAM. CSP loads first. You can use CSUP to create common methods for use across scripts and integrations.

> **Note:** CSP and CSUP can’t be attached to integrations you create, so any changes you implement are not available for other users.

### Use Script Helper for common integration functions

Script Helper includes functions for common server tasks. For example, you can format tables, manipulate data, and post to the War Room. Before creating a function for use across several scripts, check whether Script Helper already provides it. If you create a function that would help other scripts, consider contributing it to [CommonServerPython](https://github.com/demisto/content/blob/master/Packs/Base/Scripts/CommonServerPython/CommonServerPython.py).

Follow these steps to create an integration in the Cortex XSIAM IDE.

1. In Cortex XSIAM, go to **Settings** → **Data Sources & Integrations** → **Add New** → **Create Integration**.
2.  Select **Create from Template**.\
    The Cortex XSIAM IDE opens with the **Integration Settings** panel, and the integration is named **New Integration**.

    > **Note:**
> If you don’t see this button, you don’t have permission to create integrations. Contact your admin for assistance.

3. [Define integration settings](create-a-sample-integration/define-sample-integration-settings.md).
4. [Write the integration code](create-a-sample-integration/write-integration-code.md).
5. [Test the integration](create-a-sample-integration/test-the-integration.md).
