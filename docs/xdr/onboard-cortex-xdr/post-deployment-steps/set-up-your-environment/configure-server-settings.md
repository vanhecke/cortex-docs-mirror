# Configure server settings

Path: Cortex XDR Documentation > Onboard Cortex XDR > Post-deployment steps > Set up your environment > Configure server settings
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/configure-server-settings
Products: cortex-xdr
Summary: Configure tenant-wide and user-specific Cortex XDR server settings.
You can configure server settings such as keyboard shortcuts, timezone, timestamp format, and custom logos for communications task emails to create a more personalized user experience in Cortex XDR. Go to Settings → Configurations → General → **Server Settings**.

> **Note:** ### Note
>
> **Note:** Keyboard shortcuts, timezone, and timestamp format are not set universally and only apply to the user who sets them.

- Keyboard Shortcuts: Enables you to change the default shortcut settings. The shortcut value must be a keyboard letter, A through Z, and cannot be the same for both shortcuts.
- Timezone: Select a specific timezone. The timezone affects the timestamps displayed in Cortex XDR, auditing logs and when exporting files.
- Timestamp Format: The format in which to display Cortex XDR data. The format affects the timestamps displayed in Cortex XDR, auditing logs and when exporting files. This setting is configured per user and not per tenant.
- Email Contacts: A list of email addresses Cortex XDR can be used as a distribution list. The defined email addresses are used to send product maintenance, updates, and new version notifications. These addresses are in addition to the email addresses registered with your Customer Support Portal account.
- Custom Logo: By default, the Cortex XDR logo displays on communication task emails. You can replace the default logo with a custom logo to match your organization's branding. Supported file formats are PNG, JPEG, SVG, and GIF. The minimum recommended image dimensions are 50px height and 50px width. The recommended maximum file size is 100 KB.
- AI Configuration: **Agents & LLM Experience:** Enable or disable the Cortex Agentic Assistant and natural-language (LLM) capabilities.
- AI Configuration: **AI Case Summarization:** Enable or disable AI-generated case names and summaries. When disabled, the system or user name and description are displayed.
- AI Configuration: **AI-Powered Causality Summary:** Enable or disable an AI-generated summary of the causality chain, displayed in the **Causality Summary** tab of the causality view.
- AI Configuration: To enable **AI Case Summarization** or **AI-Powered Causality Summary**, **Agents & LLM Experience** must be enabled.
- AI Configuration: For multi-tenant/MSSP environments, the Cortex Agentic Assistant, AI case summarization, and AI-powered causality summary are not available in the main tenant.
- Password Protection (for downloaded files): Enable password protection when downloading retrieved files from an endpoint. This prevents users from opening potentially malicious files. Administrator permissions required. &gt; **Note:** &gt; If the **Password Protection (for downloaded files)** setting under Settings → Configuration → General → Server Settings is enabled, enter the password 'suspicious' to download the file.
- Google Maps Key: Enter the Google Maps API key to display the physical location of an entity on a Google map.
- Scope-Based Access Control (SBAC): **Permissive:** Enables users with at least one scope tag to access the relevant entity with that same tag.
- Scope-Based Access Control (SBAC): **Restrictive:** Users must have all the scoped tags that are tagged within the relevant entity of the system.
- XQL Configuration: Enables setting case sensitivity across Cortex XDR. By default, this setting is set to **false** and field values are evaluated as case insensitive. This setting overwrites any other default configuration except for BIOCs, which will remain case-insensitive no matter what this configuration is set to. &gt; **Note:** &gt; From Cortex XDR version 3.3, the default case sensitivity setting was changed to case insensitive (**config case_sensitive = false**). If you've been using Cortex XDR before this version was released, the default case sensitivity setting is still configured to be case sensitive (**config case_sensitive = true**).
- Define the cases target MTTR per issue severity: Determines within how many days and hours you want issues resolved according to the issue severity **Critical**, **High**, **Medium**, and **Low**. The defined MTTR is used to display the Resolved Issue MTTR dashboard widgets.
- Access Context Switching: Allows users to switch between their assigned user groups within a single session without requiring a re-login to adopt the specific permissions, data scope, and objects. By default, this setting is disabled. When enabled, users see their active access context in the navigation bar and can select a different assigned group from a dropdown menu. Administrators can also use this to adopt a specific user group context for troubleshooting purposes. **Note:** This option is not available by default. To enable it in your tenant, contact your [Customer Support Team](https://support.paloaltonetworks.com/Support/Index).
- Impersonation Role: **Read-only:** Default setting; grants read-only access to your tenant.
- Impersonation Role: **Support-related actions:** Grants permissions to tech support file collection, dump file collection, investigation query, correlation rule, BIOC and IOC rule editing, alert starring, exclusion, and exception editing
- Impersonation Role: **Full role permissions:** No limitations are applied; grants full permissions to all actions and content on your tenant
- Prisma Cloud Compute Tenant Pairing: &gt; **Note:** &gt; **Notice** &gt; Requires a Cortex XDR Pro license To enable the capabilities of the Cloud Security Agent, the Prisma Cloud Compute tenant must be paired with an existing Cortex XDR tenant. Pairing is one-to-one, with the two tenants being in the same region. For more information, see [Pairing Prisma Cloud with Cortex XDR](https://docs-cortex.paloaltonetworks.com/r/Cortex-XDR/Cortex-XDR-Documentation/Pairing-Prisma-Cloud-Compute-with-Cortex-XDR).
- Case display modes: Allow users the access the Cases page in legacy mode.
- Caching: Improve performance on the Cases and Issues pages by enabling a temporary data cache. &gt; **Note:** &gt; In MSSP environments, this option is not available on the parent tenant.
