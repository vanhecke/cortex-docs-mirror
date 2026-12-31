# Retrieve support file password
> Learn how to retrieve the password to access files from the Tech Support File (TSF), which is generated in a zip format protected by an encrypted password.
Applies to: XDR
Other versions: CLOUD-RT `../../../endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/retrieve-support-file-password.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-endpoints/retrieve-support-file-password.md`; XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-endpoints/retrieve-support-file-password.md`; XSIAM `../../endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/retrieve-support-file-password.md`
src: cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/retrieve-support-file-password

The Cortex XDR agent generates the Tech Support File (TSF) as a password-protected zip archive. The TSF is packaged inside an outer archive that also contains a metadata file with the encrypted token used to retrieve the password. Follow the steps below to retrieve the password and unzip the file.

The TSF is generated in either of two ways:

* **Remotely from Cortex XDR -** The **Retrieve Support File** action is initiated from the **Action Center** or from an endpoint's page. The resulting archive is downloaded from the Action Center.
* **Locally from the endpoint** - The `cytool log collect` command is run on the endpoint's command line. The resulting archive is saved on the endpoint's local filesystem.

### Locate the token

Find the encrypted token inside the archive.

1. Open the outer archive that contains the TSF. This is either the file you downloaded from the **Action Center** or the file saved locally on the endpoint.
2. Locate and open the metadata file (typically named `_CRYPTO-INFO`).
3. Copy the encrypted token string it contains.

### Retrieve the TSF file password

The next steps depend on how the TSF was generated.

**From the Action Center**

Follow these steps if the TSF was downloaded from the **Action Center**.

1. Go to **Action Center** → **All Actions**.
2. Locate your **Support File Retrieval** action.
3. Right-click the action and select **Retrieve Support File Password**.
4. In the **Retrieve Support File Password** dialog box, in the **Encrypted Password** field, paste the token that you copied in Step 1.
5. Click the copy button to copy the displayed password and then click **Ok**. Use the password to unzip the TSF file.

**From the endpoint**

Follow these steps if the TSF was collected locally by running the `cytool log collect` command on the endpoint's command line.

1. Go to **Inventory** → **Endpoints** → **All Endpoints**.
2. At the top of the page, click the key icon  (**Tokens and Passwords**) and select **Retrieve Support File Password**.
3. In the **Retrieve Support File Password** dialog box, in the **Encrypted Password** field, paste the token that you copied in Step 1.
4. Click the copy button to copy the password displayed and then click **Ok**. Use the password to unzip the TSF file.
