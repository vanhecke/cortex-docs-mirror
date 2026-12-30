# Set up Microsoft Entra ID as the Identity Provider Using SAML 2.0

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Set up authentication > Set up Microsoft Entra ID as the Identity Provider Using SAML 2.0
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0
Products: cortex-xsiam, admin
Summary: Configure Microsoft Entra ID SAML 2.0 single sign-on, security group claims, and user group mapping for Cortex XSIAM.
This topic provides specific instructions for using Microsoft Entra ID (formerly Azure AD) to authenticate your Cortex XSIAM users. As Microsoft Entra ID is a third-party software, specific procedures, and screenshots may change without notice. We encourage you to also review the [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/add-application-portal-setup-sso).

To configure SAML SSO in Cortex XSIAM, you must be a user who can access the Cortex XSIAM tenant and have either the Account Admin or Instance Administrator role assigned.

The following video is a step-by-step guide configuring SSO for Microsoft Entra ID: [Microsoft Entra ID SSO](https://www.youtube.com/watch?v=nwF3hY3wgc0).

**Task 1. Configure Microsoft Entra ID Security Groups**

Within Microsoft Entra ID, assign users to [security groups](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/how-to-manage-groups) that match the user groups they will belong to in Cortex XSIAM. Users can be assigned to multiple Microsoft Entra ID groups and receive permissions associated with multiple user groups in Cortex XSIAM. Use an identifying word or phrase, such as Cortex XSIAM, within the group names. For example, Cortex XSIAM Analysts. This allows you to send only relevant group information to Cortex XSIAM, based on a filter you will set in the group attribute statement.

**Task 2. Copy Single SSO and Audience URI Values from Cortex XSIAM**

1. In Cortex XSIAM go to Settings → Configurations → Access Management → **Authentication Settings**.
2.  In the **Login Options** tab, toggle **SSO Disabled** to on.

    By default, SSO is disabled in Cortex XSIAM.
3. Expand the **SSO Integration** settings.
4.  Copy and save the values for **Single Sign-On URL** and **Audience URI (SP Entity ID)**.

    Both values are needed to configure your IdP settings.

    &gt; **Note:**
&gt; ImportantWhen copying the **Single Sign-On URL** value, remove `idp/saml` and leave the trailing `/`.
&gt; For example, if the **Single Sign-On URL** is `https://clientname.panproduct.region.paloaltonetworks.com/idp/saml`, just copy `https://clientname.panproduct.region.paloaltonetworks.com/`.

5. You cannot save the enabled SSO Integration at this time, as it requires values from your IdP.

**Task 3. Configure Cortex XSIAM Application in Microsoft Entra ID**

1.  From within Microsoft Entra ID, create a Cortex XSIAM application and **Edit** the **Basic SAML Configuration**.

    [image: Azure-Basic-SAML-8.png]
2.  Paste the **Single sign-on URL** and the **Audience URI (SP Entity ID)** that you copied from the Cortex XSIAM SSO settings. The **Single sign-on URL** from Cortex XSIAM should be pasted in the **Reply URL** and the **Sign on URL** fields. The **Audience URI (SP Entity ID)** value from Cortex XSIAM should be pasted in the **Identifier (Entity ID)** and **Relay State** fields. This allows users to log in to Cortex XSIAM directly from Microsoft Entra ID.

    [image: azure-basic-saml.png]
3.  In the **SAML Certificates** section, click **Edit** and verify that Microsoft Entra ID is configured to sign both the response and the assertion.

    [image: Azure-Sign-Certificate-8.png]
4.  To have Microsoft Entra ID send group membership for the user in the SAML token, you must **+ Add a group claim** in the **Attributes &amp; Claims** section. Send the **Security groups**, using the source attribute **Group ID**. Use the word or phrase you selected when configuring Microsoft Entra ID security groups (such as Cortex XSIAM) to create a filter. Customize the name of the group claim as **memberOf**.

    [image: Azure-memberof-Group-8.png]
5. In addition to group membership, verify that there are also claims for:
   * Email address
   * First Name
   * Last Name

**Task 4. Copy Login URL, Microsoft Entra ID Identifier, and Attribute Claims**

1.  In Microsoft Entra ID, from the **Single sign-on** page, in the **Set up Cortex XSIAM Production** section, copy the values for the **Login URL** and **Microsoft Entra ID Identifier**. You need these values to configure the SSO Integration in Cortex XSIAM.

    [image: Azure-XSOAR-Settings-8.png]
2.  **Edit** **Attributes &amp; Claims** and copy the values in the **Claim name** column. The claim name is case sensitive. You need these values to configure the SSO Integration in Cortex XSIAM.

    &gt; **Note:**
&gt; NoteThe default attributes shown on the main single sign-on page in Microsoft Entra ID are not the values you need. You must click **Edit** next to **Attributes and Claims** to view and copy the actual values.

    [image: Azure-claim-names-8.png]

**Task 5. Download the Certificate**

From the SAML Certificates section in Microsoft Entra ID, **Download** the **Certificate (Base64)**. You need the contents of this file to configure the Cortex XSIAM SSO Integration.

[image: Azure-download-certificate-8.png]

**Task 6. Copy the Source IDs for Microsoft Entra ID Security Groups**

The claim for the [membership attribute](#UUID-1192642a-c44e-58e5-4af1-b3654ab2e41a_N1698222696896) that is sent to Cortex XSIAM uses the **Object Id** of the group. The **Object Id** is different from the Microsoft Entra ID security group name. You can find the **Object Id** for each of your Microsoft Entra ID security groups by navigating to **Users and groups** in Microsoft Entra ID, clicking on the group name, and viewing the **Object id**. Create a list of the group names and corresponding **Object Ids** for every Microsoft Entra ID security group you want to map to a Cortex XSIAM user group.

**Task 7. Configure the Cortex XSIAM SSO Integration**

1. In Cortex XSIAM go to Settings → Configurations → Access Management → **Authentication Settings**.
2.  In the **Login Options** tab, toggle **SSO Disabled** to on.

    By default, SSO is disabled in Cortex XSIAM.
3. Expand the **SSO Integration** settings.
4.  Use the following table to complete the SSO Integration settings, based on the values you saved from Microsoft Entra ID.

| Microsoft Entra ID | Cortex XSIAM Field |
| --- | --- |
| Login URL | IdP SSO URL |
| Microsoft Entra ID Identifier | IdP Issuer ID |
| Contents of the downloaded certificate file. | X.509 Certificate |
5.  In the **IdP Attributes Mapping** section, enter the attribute claim names from Microsoft Entra ID. The names are case sensitive and must match exactly.

    &gt; **Note:**
&gt; NoteThe attribute claim name must exactly match the value sent by your IdP. In some cases, this may be the full attribute name/namespace, depending on the configuration of our IdP

    [image: Azure-XSOAR-Attributes-8.png]
6. (Optional) Under **Advanced Settings**, select the checkboxes for **ADFS** and **Compress encode URL (ADFS)**. In some circumstances, these fields may be required by your Microsoft Entra ID configuration.
7. Save your settings.

**Task 8. Map SAML Group Memberships to Cortex XSIAM User Groups**

1. Select Settings → Configurations → Access Management → **User Groups**.
2. Right-click a user group and select **Edit Group**.
3. In the **SAML Group Mapping** field add the Microsoft Entra ID group(s) Object Ids that should be associated with this user group. Multiple Object Ids should be separated with a comma. The Microsoft Entra ID group Object Id must match the exact value sent in the token.
4. Save your settings.
5. Repeat for each user group.

**Task 9. Test SSO Login**

1.  Go to the Cortex XSIAM tenant URL and **Sign-In with SSO**.

    &gt; **Note:**
&gt; NoteWhen using SAML 2.0, users are required to authenticate by logging in directly at the tenant URL. They cannot log in via Cortex Gateway.

2. After authentication to Microsoft Entra ID, you are redirected again to the Cortex XSIAM tenant.
3.  When logged in, validate that you have been assigned the proper roles.

    To view your role and any role assigned to a user group you are a member of, click your name in the bottom left-hand corner, and click **About**.

    &gt; **Note:**
&gt; NoteIf users are not receiving the expected permissions after logging in, use the **Management Audit Logs** page to troubleshoot. The logs help you verify if the Microsoft Entra ID Object IDs are correctly matching your local Cortex XSIAM user groups during the authentication sequence.
