# Set up Okta as the Identity Provider Using SAML 2.0

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Set up authentication > Set up Okta as the Identity Provider Using SAML 2.0
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/set-up-authentication/set-up-okta-as-the-identity-provider-using-saml-2.0
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/set-up-authentication/set-up-okta-as-the-identity-provider-using-saml-2.0
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/deployment-checklist/set-up-authentication/set-up-okta-as-the-identity-provider-using-saml-2.0
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/set-up-authentication/set-up-okta-as-the-identity-provider-using-saml-2.0
Applies to: Cortex Cloud, Cortex Data Security, Cortex AgentiX
Products: cortex-cloud-runtime, cortex-cloud
Summary: Configure Okta as a SAML 2.0 identity provider.

This topic provides specific instructions for using Okta to authenticate your Cortex Cloud users. As Okta is a third-party software, specific procedures, and screenshots may change without notice. We encourage you to also review the [Okta documentation for app integrations](https://help.okta.com/oie/en-us/content/topics/apps/apps_apps.htm).

To configure SAML SSO in Cortex Cloud, you must be a user who can access the Cortex Cloud tenant and have either the Account Admin or Instance Administrator role assigned.

**Task 1. Configure Okta Groups**

Within Okta, assign users to [groups](https://help.okta.com/asa/en-us/content/topics/adv_server_access/docs/setup/create-a-group.htm) that match the user groups they will belong to in Cortex Cloud. Users can be assigned to multiple Okta groups and receive permissions associated with multiple user groups in Cortex Cloud. Use an identifying word or phrase, such as Cortex Cloud, within the group names. For example, Cortex Cloud Analysts. This allows you to send only relevant group information to Cortex Cloud, based on a filter you will set in the group attribute statement.

Create a list of the Okta groups and their corresponding Cortex Cloud user groups (or the Cortex Cloud user groups you intend to create) and save this list for later use when configuring user groups in Cortex Cloud.

**Task 2. Copy Single SSO and Audience URI Values from Cortex Cloud**

1. Expand the **SSO Integration** settings.
2.  Copy and save the values for **Single Sign-On URL** and **Audience URI (SP Entity ID)**.

    Both values are needed to configure your IdP settings.

    You cannot save the enabled SSO Integration at this time, as it requires values from your IdP.

**Task 3. Configure Cortex Cloud Application in Okta**

1. In Okta, create a Cortex Cloud application and **Edit** the **SAML Settings**.
2. Paste the **Single sign-on URL** and the **Audience URI (SP Entity ID)** that you copied from the Cortex Cloud SSO settings. The Audience URI should also be pasted in the **Default RelayState** field, which allows users to log in to Cortex Cloud directly from the Okta dashboard.
3. Click **Show Advanced Settings**, verify that Okta is configured to sign both the response and the assertion signature for the SAML token, and then click **Hide Advanced Settings**.
4.  Cortex Cloud requires the IdP to send four attributes in the SAML token for the authenticating user.

    * Email address
    * Group membership
    * First Name
    * Last Name

    Configure Okta to send group memberships of the users using the `memberOf` attribute. Use the word or phrase you selected when configuring Okta groups (such as Cortex Cloud) to create a filter for the relevant groups.
5. Copy the exact names of the attribute statements from Okta and save them, as they are required to configure the Cortex Cloud SSO integration. In the example above, the names are FirstName, LastName, Email, and memberOf. The attribute names are case-sensitive.

**Task 4. Copy IdP SSO URL, Identity Provider Issuer, and X.509 Certificate Values**

1. In Okta, from your Cortex Cloud application page, click **View SAML setup instructions**. If you do not see this button, verify you are on the **Sign On** tab of the application.
2. Copy and save the values for **Identity Provider Single Sign-On URL**, **Identity Provider Insurer**, and the **X.509 Certificate**. These values are needed to configure your Cortex Cloud SSO Integration.

**Task 5. Configure the Cortex Cloud SSO Integration**

1. Expand the **SSO Integration** settings.
2.  Use the following table to complete the SSO Integration settings, based on the values you saved from Okta.

| Okta | Cortex Cloud Field |
| --- | --- |
| Identity Provider Single Sign-On URL | IdP SSO URL |
| Identity Provider Issuer | IdP Issuer ID |
| X.509 Certificate | X.509 Certificate |
3. In the **IdP Attributes Mapping** section, enter the attribute names from Okta. The names are case-sensitive and must match exactly.
4. **Save** your settings.

**Task 6. Map SAML Group Memberships to Cortex Cloud User Groups**

1. Right-click a user group and select **Edit Group**.
2. In the **SAML Group Mapping** field add the Okta group(s) that should be associated with this user group. Multiple groups should be separated with a comma. The Okta group name must match the exact value sent in the token.
3. **Save** your settings.
4. Repeat for each user group.

**Task 7. Test SSO Login**

1.  Go to the Cortex Cloud tenant URL and **Sign-In with SSO**.

    &gt; **Note:**
&gt; NoteWhen using SAML 2.0, users are required to authenticate by logging in directly at the tenant URL. They cannot log in via Cortex Gateway.

2. After authentication to Okta, you are redirected again to the Cortex Cloud tenant.
3.  When logged in, validate that you have been assigned the proper roles.

    To view your role and any role assigned to a user group you are a member of, click your name in the bottom left-hand corner, and click **About**.

    &gt; **Note:**
&gt; NoteTo verify that your Okta groups are mapping correctly to Cortex Cloud user groups, you can monitor the **Management Audit Logs** page. The logs record successful group matches and assignments, allowing you to confirm that the `memberOf` attributes from Okta are being processed as expected.
