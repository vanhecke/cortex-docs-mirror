# Set up Microsoft Entra ID as the Identity Provider Using SAML 2.0
> Configure Microsoft Entra ID SAML 2.0 single sign-on, security group claims, and user group mapping for Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: admin
Other versions: XDR `../../../onboard-cortex-xdr/deployment-steps/set-up-authentication/authenticate-users-using-sso-1/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0.md`; XDR `../../../onboard-cortex-xdr/deployment-steps/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0.md`
src: cortex-xsiam/onboard-cortex-xsiam/deployment-steps/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0, data-security-documentation/onboard-and-configure/deployment-checklist/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0, cortex-agentix/configure-cortex-agentix/users-and-roles-management/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0

This topic provides specific instructions for using Microsoft Entra ID (formerly Azure AD) to authenticate your Cortex users. As Microsoft Entra ID is a third-party software, specific procedures, and screenshots may change without notice. We encourage you to also review the [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/add-application-portal-setup-sso).

To configure SAML SSO in Cortex, you must be a user who can access the Cortex tenant and have either the Account Admin or Instance Administrator role assigned.

The following video is a step-by-step guide configuring SSO for Microsoft Entra ID: [Microsoft Entra ID SSO](https://www.youtube.com/watch?v=nwF3hY3wgc0).

**Task 1. Configure Microsoft Entra ID Security Groups**

Within Microsoft Entra ID, assign users to [security groups](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/how-to-manage-groups) that match the user groups they will belong to in Cortex. Users can be assigned to multiple Microsoft Entra ID groups and receive permissions associated with multiple user groups in Cortex. Use an identifying word or phrase, such as Cortex, within the group names. For example, Cortex Analysts. This allows you to send only relevant group information to Cortex, based on a filter you will set in the group attribute statement.

**Task 2. Copy Single SSO and Audience URI Values from Cortex**

[only XSIAM]

1. In Cortex XSIAM go to Settings → Configurations → Access Management → **Authentication Settings**.
2.  In the **Login Options** tab, toggle **SSO Disabled** to on.

    By default, SSO is disabled in Cortex XSIAM.
3. Expand the **SSO Integration** settings.
4.  Copy and save the values for **Single Sign-On URL** and **Audience URI (SP Entity ID)**.

[/only]

[only CLOUD-PM CLOUD-RT DSPM AGENTIX]

1. By default, SSO is disabled in Cortex.
2. Expand the **SSO Integration** settings.
3.  Copy and save the values for **Single Sign-On URL** and **Audience URI (SP Entity ID)**.

[/only]

    Both values are needed to configure your IdP settings.

### Important
When copying the **Single Sign-On URL** value, remove `idp/saml` and leave the trailing `/`.
For example, if the **Single Sign-On URL** is `https://clientname.panproduct.region.paloaltonetworks.com/idp/saml`, just copy `https://clientname.panproduct.region.paloaltonetworks.com/`.

[only XSIAM]

5. You cannot save the enabled SSO Integration at this time, as it requires values from your IdP.

[/only]

[only CLOUD-PM CLOUD-RT DSPM AGENTIX]

4. You cannot save the enabled SSO Integration at this time, as it requires values from your IdP.

[/only]

**Task 3. Configure Cortex Application in Microsoft Entra ID**

[only CLOUD-RT DSPM]

#### Configure the Cortex application

[/only]

1.  From within Microsoft Entra ID, create a Cortex application and **Edit** the **Basic SAML Configuration**.

[only XSIAM CLOUD-RT DSPM]

    [icon: Azure Basic SAML 8]
2.  Paste the **Single sign-on URL** and the **Audience URI (SP Entity ID)** that you copied from the Cortex SSO settings. The **Single sign-on URL** from Cortex should be pasted in the **Reply URL** and the **Sign on URL** fields. The **Audience URI (SP Entity ID)** value from Cortex should be pasted in the **Identifier (Entity ID)** and **Relay State** fields. This allows users to log in to Cortex directly from Microsoft Entra ID.

    [icon: azure basic saml]
3.  In the **SAML Certificates** section, click **Edit** and verify that Microsoft Entra ID is configured to sign both the response and the assertion.

    [icon: Azure Sign Certificate 8]
4.  To have Microsoft Entra ID send group membership for the user in the SAML token, you must **+ Add a group claim** in the **Attributes & Claims** section. Send the **Security groups**, using the source attribute **Group ID**. Use the word or phrase you selected when configuring Microsoft Entra ID security groups (such as Cortex) to create a filter. Customize the name of the group claim as **memberOf**.

    [icon: Azure memberof Group 8]
5. In addition to group membership, verify that there are also claims for:
   * Email address
   * First Name
   * Last Name

[/only]

[only CLOUD-PM AGENTIX]

2.  Paste the **Single sign-on URL** and the **Audience URI (SP Entity ID)** that you copied from the Cortex SSO settings. The **Single sign-on URL** from Cortex should be pasted in the **Reply URL** and the **Sign on URL** fields. The **Audience URI (SP Entity ID)** value from Cortex should be pasted in the **Identifier (Entity ID)** and **Relay State** fields. This allows users to log in to Cortex directly from Microsoft Entra ID.

3.  In the **SAML Certificates** section, click **Edit** and verify that Microsoft Entra ID is configured to sign both the response and the assertion.

4.  To have Microsoft Entra ID send group membership for the user in the SAML token, you must **+ Add a group claim** in the **Attributes & Claims** section. Send the **Security groups**, using the source attribute **Group ID**. Use the word or phrase you selected when configuring Microsoft Entra ID security groups (such as Cortex) to create a filter. Customize the name of the group claim as **memberOf**.

5. In addition to group membership, verify that there are also claims for:
   * Email address
   * First Name
   * Last Name

[/only]

**Task 4. Copy Login URL, Microsoft Entra ID Identifier, and Attribute Claims**

1.  In Microsoft Entra ID, from the **Single sign-on** page, in the **Set up Cortex Production** section, copy the values for the **Login URL** and **Microsoft Entra ID Identifier**. You need these values to configure the SSO Integration in Cortex.

[only XSIAM CLOUD-RT DSPM]

    [icon: Azure XSOAR Settings 8]
2.  **Edit** **Attributes & Claims** and copy the values in the **Claim name** column. The claim name is case sensitive. You need these values to configure the SSO Integration in Cortex.

[/only]

[only CLOUD-PM AGENTIX]

2.  **Edit** **Attributes & Claims** and copy the values in the **Claim name** column. The claim name is case sensitive. You need these values to configure the SSO Integration in Cortex.

[/only]

### Note
The default attributes shown on the main single sign-on page in Microsoft Entra ID are not the values you need. You must click **Edit** next to **Attributes and Claims** to view and copy the actual values.

[only XSIAM CLOUD-RT DSPM]

    [icon: Azure claim names 8]

[/only]

**Task 5. Download the Certificate**

From the SAML Certificates section in Microsoft Entra ID, **Download** the **Certificate (Base64)**. You need the contents of this file to configure the Cortex SSO Integration.

[only XSIAM CLOUD-RT DSPM]

[icon: Azure download certificate 8]

[/only]

**Task 6. Copy the Source IDs for Microsoft Entra ID Security Groups**

[only XSIAM CLOUD-PM AGENTIX]

The claim for the membership attribute that is sent to Cortex uses the **Object Id** of the group. The **Object Id** is different from the Microsoft Entra ID security group name. You can find the **Object Id** for each of your Microsoft Entra ID security groups by navigating to **Users and groups** in Microsoft Entra ID, clicking on the group name, and viewing the **Object id**. Create a list of the group names and corresponding **Object Ids** for every Microsoft Entra ID security group you want to map to a Cortex user group.

[/only]

[only CLOUD-RT]

The group claim sent to Cortex Cloud uses the **Object Id** of the group. The **Object Id** is different from the Microsoft Entra ID security group name. You can find the **Object Id** for each of your Microsoft Entra ID security groups by navigating to **Users and groups** in Microsoft Entra ID, clicking on the group name, and viewing the **Object id**. Create a list of the group names and corresponding **Object Ids** for every Microsoft Entra ID security group you want to map to a Cortex Cloud user group.

[/only]

[only DSPM]

The group claim sent to Cortex Data Security uses the **Object Id** of the group. The **Object Id** is different from the Microsoft Entra ID security group name. You can find the **Object Id** for each of your Microsoft Entra ID security groups by navigating to **Users and groups** in Microsoft Entra ID, clicking on the group name, and viewing the **Object id**. Create a list of the group names and corresponding **Object Ids** for every Microsoft Entra ID security group you want to map to a Cortex Data Security user group.

[/only]

**Task 7. Configure the Cortex SSO Integration**

[only XSIAM]

1. In Cortex XSIAM go to Settings → Configurations → Access Management → **Authentication Settings**.
2.  In the **Login Options** tab, toggle **SSO Disabled** to on.

    By default, SSO is disabled in Cortex XSIAM.
3. Expand the **SSO Integration** settings.
4.  Use the following table to complete the SSO Integration settings, based on the values you saved from Microsoft Entra ID.

| Microsoft Entra ID | Cortex XSIAM Field |
|---|---|
| Login URL | IdP SSO URL |
| Microsoft Entra ID Identifier | IdP Issuer ID |
| Contents of the downloaded certificate file. | X.509 Certificate |
5.  In the **IdP Attributes Mapping** section, enter the attribute claim names from Microsoft Entra ID. The names are case sensitive and must match exactly.

[/only]

[only CLOUD-PM CLOUD-RT DSPM AGENTIX]

1. By default, SSO is disabled in Cortex.
2. Expand the **SSO Integration** settings.
3.  Use the following table to complete the SSO Integration settings, based on the values you saved from Microsoft Entra ID.

| Microsoft Entra ID | Cortex Field |
|---|---|
| Login URL | IdP SSO URL |
| Microsoft Entra ID Identifier | IdP Issuer ID |
| Contents of the downloaded certificate file. | X.509 Certificate |
4.  In the **IdP Attributes Mapping** section, enter the attribute claim names from Microsoft Entra ID. The names are case sensitive and must match exactly.

[/only]

### Note
The attribute claim name must exactly match the value sent by your IdP. In some cases, this may be the full attribute name/namespace, depending on the configuration of our IdP

[only XSIAM]

    [icon: Azure XSOAR Attributes 8]
6. (Optional) Under **Advanced Settings**, select the checkboxes for **ADFS** and **Compress encode URL (ADFS)**. In some circumstances, these fields may be required by your Microsoft Entra ID configuration.
7. Save your settings.

[/only]

[only CLOUD-PM AGENTIX]

5. (Optional) Under **Advanced Settings**, select the checkboxes for **ADFS** and **Compress encode URL (ADFS)**. In some circumstances, these fields may be required by your Microsoft Entra ID configuration.
6. Save your settings.

[/only]

[only CLOUD-RT DSPM]

    [icon: Azure XSOAR Attributes 8]
5. (Optional) Under **Advanced Settings**, select the checkboxes for **ADFS** and **Compress encode URL (ADFS)**. In some circumstances, these fields may be required by your Microsoft Entra ID configuration.
6. Save your settings.

[/only]

**Task 8. Map SAML Group Memberships to Cortex User Groups**

[only XSIAM]

1. Select Settings → Configurations → Access Management → **User Groups**.
2. Right-click a user group and select **Edit Group**.
3. In the **SAML Group Mapping** field add the Microsoft Entra ID group(s) Object Ids that should be associated with this user group. Multiple Object Ids should be separated with a comma. The Microsoft Entra ID group Object Id must match the exact value sent in the token.
4. Save your settings.
5. Repeat for each user group.

[/only]

[only CLOUD-PM CLOUD-RT DSPM AGENTIX]

1. Right-click a user group and select **Edit Group**.
2. In the **SAML Group Mapping** field add the Microsoft Entra ID group(s) Object Ids that should be associated with this user group. Multiple Object Ids should be separated with a comma. The Microsoft Entra ID group Object Id must match the exact value sent in the token.
3. Save your settings.
4. Repeat for each user group.

[/only]

**Task 9. Test SSO Login**

1.  Go to the Cortex tenant URL and **Sign-In with SSO**.

### Note
When using SAML 2.0, users are required to authenticate by logging in directly at the tenant URL. They cannot log in via Cortex Gateway.

2. After authentication to Microsoft Entra ID, you are redirected again to the Cortex tenant.
3.  When logged in, validate that you have been assigned the proper roles.

    To view your role and any role assigned to a user group you are a member of, click your name in the bottom left-hand corner, and click **About**.

#### Note
If users are not receiving the expected permissions after logging in, use the **Management Audit Logs** page to troubleshoot. The logs help you verify if the Microsoft Entra ID Object IDs are correctly matching your local Cortex user groups during the authentication sequence.
