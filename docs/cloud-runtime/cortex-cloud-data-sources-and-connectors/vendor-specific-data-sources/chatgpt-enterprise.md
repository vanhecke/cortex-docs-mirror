# ChatGPT Enterprise

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > ChatGPT Enterprise
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/chatgpt-enterprise
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/chatgpt-enterprise/chatgpt-enterprise
Applies to: Cortex Cloud
Summary: Use ChatGPT Enterprise data with Cortex Cloud.

This capability is available with any active Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security license, or Cortex XSIAM Enterprise license with Cloud Posture Security license.

This connector includes the following capabilities and sub-capabilities (if applicable):

* Agent Security Scanning

### How to configure the ChatGPT Enterprise connector [](#how-to-configure-the-aha-connector)

To access ChatGPT Enterprise, Cortex Cloud requires the following information, which you will specify during the connection process:

* Organization ID
* Workspace ID
* API Key

#### Task 1: ChatGPT Enterprise & OpenAI Configuration

1. Sign in to your ChatGPT Enterprise instance.
2. Fetch the Organization ID and Workspace ID from ChatGPT Settings (ChatGPT > Manage Workspace > Settings).
3. To fetch the Secret Key, go to the OpenAI API-Keys site and click **+ Create new secret key**.
   1. On the Create new secret key page, enter the required details and click Create secret key.
   2. During key generation, ensure that the Permissions is set to All. (OpenAI will revoke it in the subsequent steps).
   3. Ensure that this key is generated in the same Organization as your ChatGPT tenant. To confirm this, select Settings on the OpenAI website and ensure the Org ID is the same as what you fetched previously.
   4. Copy the new key and keep it handy.
   5.  To enable the generated key for the Compliance API scopes, send an email to support@openai.com with the following information:

       * Last 4 characters of the generated API Key
       * Key Name
       * Created By Name
       * Requested Scope - Read. Ensure that the generated key is unique for Cortex Cloud and not used in any other product. For example, you cannot use the same key for both Data Security and Cortex Cloud since the scope is different for both of them.
       * Organization ID

       \
       Reference ChatGPT API Reference for more details. After OpenAI enables the key for the Compliance API, proceed to add the ChatGPT Enterprise connector.

#### Task 2: Connect ChatGPT Enterprise to Cortex Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Sources or Integrations** page, search for ChatGPT Enterprise.
4. Under **Recommended**, hover over the new ChatGPT Enterprise integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under **Connection**, enter your Organization ID, Workspace ID, and API Key.
9. Under **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message indicates that ChatGPT Enterprise is successfully connected. Confirm the Summary details and click **Save instance**.
