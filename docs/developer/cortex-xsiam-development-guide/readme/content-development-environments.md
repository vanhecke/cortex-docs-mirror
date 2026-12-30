# Content development environments

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments
Products: cortex-xsiam
Summary: Cortex XSIAM development environments and tools for content authors.
Cortex XSIAM offers several tools for development, including an IDE in the tenant, a Visual Studio Code extension, and the Demisto SDK Python library.

When creating complex integrations and scripts, we recommend using a full development environment. Options include:

* [Local development environment](content-development-environments/set-up-a-local-development-environment.md)
* [GitHub Codespace environment](content-development-environments/set-up-a-github-codespace-environment.md)
* [Containerized development environment](content-development-environments/set-up-a-containerized-development-environment.md)

### Content developed in the tenant

The following content items should be developed from within the Cortex XSIAM tenant:

* Playbooks
* Issue fields, layouts, and rules
* Indicator fields, types, and layouts
* Classifiers and Mappers
* Widgets
* Dashboards

Once the resource is developed in the Cortex XSIAM tenant, you can download it using `demisto-sdk download -i "$NAME_OF_RESOURCE"` or export it from the tenant.

### Content developed in Visual Studio Code

For integrations and scripts, when creating content to use within Cortex XSIAM or for contribution as a community-supported content pack, the tenant may be sufficient. For more complex development needs, or if you plan on contributing content as a partner-supported content pack or a modification to partner-supported content, we recommend Visual Studio Code.

The [Visual Studio Code extension](content-development-environments/visual-studio-code-extension.md) should be installed locally and can be used with a regular local development environment or GitHub Codespaces. It is included by default with the containerized development environment. We also recommend installing Demisto SDK to upload, download, and run code on Cortex XSIAM directly from your operating system shell. Demisto SDK is included by default with the containerized development environment.

> **Note:** To develop content for contribution as a partner-supported content pack, or to submit modifications to partner-supported content packs, you are required to set up a full development environment.
