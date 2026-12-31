# Set up Microsoft Entra ID as the Identity Provider Using SAML 2.0
> Configure Microsoft Entra ID SAML single sign-on for Cortex XDR.
Applies to: XDR
Other versions: XDR `../set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0.md`; XSIAM CLOUD-PM CLOUD-RT DSPM AGENTIX `../../../../onboard-cortex-xsiam/deployment-steps/set-up-authentication/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0.md`
src: cortex-xdr/onboard-cortex-xdr/deployment-steps/set-up-authentication/authenticate-users-using-sso-1/set-up-microsoft-entra-id-as-the-identity-provider-using-saml-2.0

This procedure configures Microsoft Entra ID to authenticate Cortex XDR users. Review the [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/add-application-portal-setup-sso) for current details.

You need Cortex XDR access and the Account Admin or Instance Administrator role.

### Configure security groups

Assign users to Microsoft Entra ID security groups that match Cortex XDR user groups. Use a common identifier in group names, such as `Cortex XDR`.

### Copy Cortex XDR values

In Cortex XDR, go to **Settings** → **Configurations** → **Access Management** → **Single Sign-On**. Expand **SSO Integration**.

Copy **Single Sign-On URL** and **Audience URI (SP Entity ID)**. Remove `idp/saml` from the Single Sign-On URL. Keep the trailing slash.

### Configure the Entra ID application

Create a Cortex XDR application and edit **Basic SAML Configuration**.

Enter the Single Sign-On URL in **Reply URL** and **Sign on URL**. Enter the Audience URI in **Identifier (Entity ID)** and **Relay State**.

Configure Microsoft Entra ID to sign both the response and assertion. Add a group claim for **Security groups** using the **Group ID** source attribute. Name the claim `memberOf`.

Verify claims exist for email address, first name, and last name.

### Copy Entra ID values

From the application **Single sign-on** page, copy the **Login URL** and **Microsoft Entra ID Identifier**.

Edit **Attributes & Claims** and record the exact claim names. Download the **Certificate (Base64)** from **SAML Certificates**.

### Record group object IDs

Open each group in **Users and groups**. Record its **Object ID**.

Cortex XDR receives the group Object ID, not the group name.

### Configure Cortex XDR

In the Cortex XDR **SSO Integration** settings, map these values:

* Entra ID **Login URL** → **IdP SSO URL**
* Entra ID **Microsoft Entra ID Identifier** → **IdP Issuer ID**
* Downloaded certificate contents → **X.509 Certificate**

Enter the recorded claim names in **IdP Attributes Mapping**. Names must match exactly. Save your changes.

### Map groups and test access

Map Entra ID group Object IDs in each Cortex XDR user group's **SAML Group Mapping** field. Separate multiple IDs with commas.

Open the Cortex XDR tenant URL and select **Sign-In with SSO**. Verify that the user receives the expected roles.

**Note:**
SAML users must sign in at the Cortex XDR tenant URL. They cannot sign in through Cortex Gateway.
