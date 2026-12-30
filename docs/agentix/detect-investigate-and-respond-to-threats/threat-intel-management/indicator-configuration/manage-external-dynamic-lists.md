# Manage external dynamic lists

Path: Cortex AgentiX Documentation > Detect, Investigate, and Respond to Threats > Threat Intel Management > Indicator configuration > Manage external dynamic lists
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/threat-intel-management/indicator-configuration/manage-external-dynamic-lists
Products: cortex-agentix
Summary: Manage external dynamic lists in Cortex AgentiX.
An External Dynamic List (EDL) is a hosted text file. In Cortex AgentiX, you can configure an EDL to share a list of Cortex AgentiX indicators with other products in your network, such as a firewall. For example, your Palo Alto Networks firewall can add IP addresses and domain data from the EDL to block or allow lists.

Cortex AgentiX hosts the following external dynamic lists that you can configure and manage:

* IP Addresses EDL
* Domain Names EDL

You can set up an EDL on the Cortex AgentiX tenant or an engine.

> **Note:** * Configuring custom certificates or private API Keys in the EDL integration instance is supported only on engines, not on the Cortex AgentiX tenant.
> * For EDL integrations on the tenant, set a username and password. Passwords must contain 15 to 64 characters and include a lower-case letter, upper-case letter, number, and special character (`!@#%`).
> **Note:** * Credentials are recommended but optional for long-running engine integrations. You can set them for all EDL integrations or a specific integration instance.

### Configure the EDL in Cortex AgentiX

1. Navigate to **Settings** → **Data Sources & Integrations** → **Add New**.
2. Search for the **Generic Export Indicators Service** integration and click **Add**.
3. If you are using an engine, add the following:
   * **Listen Port:** This port provides access to the EDL service within Cortex AgentiX. Use a unique port for each long-running integration instance.
   * **Run on single engine:** Select the engine from a drop-down.
4.  Enter an indicator query.

    The query updates the EDL list. To view expected results, run `!findIndicators query=<your query>` from the Cortex AgentiX CLI. Field names in your query must match the machine name for each field.
5. Enter the maximum list size.\
   If an indicator query returns more indicators than the EDL list size, the list is populated with the most recent `n` indicators sorted by their last seen timestamp, where `n` is the maximum size of the EDL.
6.  Do one of the following:

    * If using EDL data on the Cortex AgentiX tenant, run a curl command to access and test the External Dynamic List with the tenant URL:\
      `https://ext-<cortex-agentix-address>/xsoar/instance/execute/<instance-name>`\
      For example:\
      `curl -v -u user:pass https://ext-mytenant.paloaltonetworks.com/xsoar/instance/execute/edl_instance_01?q=type:ip`
    * If using EDL data on an engine, run the following curl command to access and test the External Dynamic List with the engine URL:\
      `http://<engine-address>:<integration listen port>/`\
      For example:\
      `curl -v -u user:pass http://<engine_address>:<listen_port>/?n=50`

    > **Note:**
> The EDL URL must always be prefixed by `ext-`.

7. Save your changes.

### Configure the Firewall to authenticate the EDL

1. Enable the firewall to authenticate the EDL.
   1. Download and save the following root certificate: [https://certs.godaddy.com/repository/gdroot-g2.crt](https://certs.godaddy.com/repository/gdroot-g2.crt).
   2. On the firewall, select Device → Certificate Management → **Certificates** and **Import** the certificate. Give the device certificate a descriptive name, and select **OK** to save the certificate.
   3. Select Device → Certificate Management → **Certificate Profile** and **Add** a new [certificate profile](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/certificate-management/configure-a-certificate-profile).
   4. Give the profile a descriptive name and **Add** the certificate to the profile.
   5. Select **OK** to save the certificate profile.
2.  Set the Cortex AgentiX EDL as the source for a firewall EDL.

    For more detailed information about how Palo Alto Networks firewall EDLs work, how you can use EDLs, and how to configure them, review how to [Use an External Dynamic List in Policy](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy).

    1. On the firewall, select Objects → **External Dynamic Lists** and **Add** a new list.
    2. Define the list **Type** as either **IP List** or **Domain List**.
    3. Enter the IP Addresses Block List URL or the Domains Block List URL that you recorded in the last step as the list **Source**.
    4. Select the **Certificate Profile** that you created in the last step.
    5. Select **Client Authentication** and enter the username and password that the firewall must use to access the EDL.
    6. Use the **Repeat** field to define how frequently the firewall retrieves the latest list from Cortex AgentiX.
    7. Click **OK** to add the new EDL.
3.  Select Policies → **Security** and **Add** or edit a security policy rule to add the Cortex AgentiX EDL as match criteria to a security policy rule.

    Review the different ways you can [Enforce Policy on an External Dynamic List](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/enforce-policy-on-an-external-dynamic-list); this topic describes the complete workflow to add an EDL as match criteria to a security policy rule.

    1. Select Policies → **Security** and **Add** or edit a security policy rule.
    2. In the **Destination** tab, select **Destination Zone** and select the external dynamic list as the **Destination Address**.
    3.  Click **OK** to save the security policy rule and **Commit** your changes.

        You do not need to perform an additional commit or make any subsequent configuration changes for the firewall to enforce the EDL as part of your security policy; even as you update the Cortex AgentiX EDL, the firewall will enforce the list most recently retrieved from Cortex AgentiX.

        > **Note:**
> You can also use the IP list and URL lists as part of a URL Filtering policy, or the domain list as part of a custom Anti-Spyware profile.
