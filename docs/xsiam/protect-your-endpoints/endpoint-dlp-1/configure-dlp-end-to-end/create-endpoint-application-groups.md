# Create endpoint application groups

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint DLP > Configure DLP end-to-end > Create endpoint application groups
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-dlp-1/configure-dlp-end-to-end/create-endpoint-application-groups
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/endpoint-dlp-1/configure-dlp-end-to-end/create-endpoint-application-groups
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Create endpoint application groups to define sources and destinations for data-in-motion rules.

Data-in-motion rules require defining both a source and a destination, which can be specified using your predefined endpoint application groups.

Choose the relevant application group type.

*   **Catalog Web Application Group**: The catalog includes SAAS applications from PAN's predefined catalog and predefined web application categories.

    > **Note:**
> NoteThe catalog lists all supported and tested applications. If an application you need is not on the list, contact support for assistance.

*   **Custom Local Application Group**: Select from the out-of-the-box local application catalog.

    For example: Create an unsanctioned chat apps group that contains the Telegram and Telegram Lite local applications.
* **Custom Web Application Group**: For example: AI chatbots, such as ChatGPT and Claude Code.
