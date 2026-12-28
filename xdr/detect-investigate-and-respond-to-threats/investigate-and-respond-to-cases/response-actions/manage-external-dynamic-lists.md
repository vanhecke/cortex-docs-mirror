---
description: Create and manage external dynamic lists for enforcement.
tags:
  - cortex-xdr
---

# Manage external dynamic lists

An External Dynamic List (EDL) is a text file hosted on an external web server that your Palo Alto Networks firewall uses to provide control over user access to IP addresses and domains that the Cortex XDR has found to be associated with an alert.

Cortex XDR hosts two external dynamic lists you can configure and manage.

* IP Addresses EDL
* Domain Names EDL

### Requirements

To maintain an EDL, you must meet the following requirements:

* Cortex XDR Pro per GB or Cortex Pro per Endpoint license
* An App Administrator, Privileged Investigator, or Privileged Security Admin role which includes EDL permissions
* Palo Alto Networks firewall running PAN-OS 9.0 or a later release
* Access to your Palo Alto Networks firewall configuration

### How to configure the EDL

{% stepper %}
{% step %}
### Enable EDL

1. Navigate to Settings → Configurations → Integrations → **External Dynamic List Integration**.
2.  **Enable External Dynamic List** and enter the **Username** and **Password** that the Palo Alto Networks firewall should use to access the EDL.

    The password must contain:

    * 15 to 64 characters
    * At least one of the following:
      * Lower-case letter
      * Upper-case letter
      * Number
      * Special character: !@#%
{% endstep %}

{% step %}
### Test the URL connection

Testing is currently only available using the following curl and Windows PowerShell commands:

**For Linux/OS/Windows**

```shell
curl https://edl-<tenant-name>.xdr.<region>.paloaltonetworks.com/block_list?type=ip -u <user>:<password>
```

**For Windows PowerShell version 5 and later**

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12$username = "username"$password = "password"$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(("{0}:{1}" -f $username,$password)))
```
{% endstep %}

{% step %}
### Record **URL**s

Record the **IP Addresses EDL URL** and the **Domains EDL URL**.

You will need these URLs in the coming steps to point the firewall to these lists.
{% endstep %}

{% step %}
### **Save** the EDL configuration
{% endstep %}

{% step %}
### Enable the firewall to authenticate the EDL

1. Download and save the following root certificate: [https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem](https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem).
2. On the firewall, select **Device → Certificate Management** → **Certificates** and **Import** the certificate. Make sure to give the device certificate a descriptive name, and select **OK** to save the certificate.
3. Select **Device → Certificate Management →** **Certificate Profile** and **Add** a new [certificate profile](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/certificate-management/configure-a-certificate-profile).
4. Give the profile a descriptive name and **Add** the certificate to the profile.
5. Select **OK** to save the certificate profile.
{% endstep %}

{% step %}
### Configure the firewall EDL

Set the Cortex XDR EDL as the source for a firewall EDL.

For more detailed information about how Palo Alto Networks firewall EDLs work, how you can use EDLs, and how to configure them, review how to [Use an External Dynamic List in Policy](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy).

1. On the firewall, select Objects → **External Dynamic Lists** and **Add** a new list.
2. Define the list **Type** as either **IP List** or **Domain List**.
3. Enter the IP Addresses Block List URL or the Domains Block List URL that you recorded in the last step as the list **Source**.
4. Select the **Certificate Profile** that you created in the last step.
5. Select **Client Authentication** and enter the username and password that the firewall must use to access the EDL.
6. Use the **Repeat** field to define how frequently the firewall retrieves the latest list from Cortex XDR .
7. Click **OK** to add the new EDL.
{% endstep %}

{% step %}
### Add the EDL to a security policy

Select Policies → **Security** and **Add** or edit a security policy rule to add the Cortex XDR EDL as match criteria to a security policy rule.

Review the different ways you can [Enforce Policy on an External Dynamic List](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/enforce-policy-on-an-external-dynamic-list); this topic describes the complete workflow to add an EDL as match criteria to a security policy rule.

1. Select Policies → **Security** and **Add** or edit a security policy rule.
2. In the **Destination** tab, select **Destination Zone** and select the external dynamic list as the **Destination Address**.
3.  Click **OK** to save the security policy rule and **Commit** your changes.

    You do not need to perform an additional commit or make any subsequent configuration changes for the firewall to enforce the EDL as part of your security policy; even as you update the EDL, the firewall will enforce the list most recently retrieved from Cortex XDR .

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Tip</h3><p>You can also use the IP list and URL lists as part of a URL Filtering policy, or the domain list as part of a custom Anti-Spyware profile.</p></div>
{% endstep %}

{% step %}
### Add an IP address or Domain to your EDL

You can add to your IP address or Domain lists as you triage alerts from the **Action Center**.

{% hint style="info" %}
### Note

Ensure EDL sizes don’t exceed your [firewall model limit](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-admin/policy/use-an-external-dynamic-list-in-policy/external-dynamic-list).
{% endhint %}

To add an IP address or Domain from the Action Center, select **Add to EDL**. You can choose to enter the IP address or Domain you want to add **Manually** or choose to **Upload File**.

During investigation, you can also **Add to EDL** from the **Actions** menu that is available from investigation pages such as the Incidents View, Causality View, IP View, or Quick Launcher.
{% endstep %}

{% step %}
### Manage EDL entries

At any time, you can view and make changes to the IP addresses and domain name lists.

1. Navigate to **Investigation & Response → Response → Action Center → Currently Applies Actions →** **External Dynamic List**.
2. Review your IP addresses and domain names lists.
3. If desired, select **New Action** to add additional IP addresses and domain names.
4. If desired, select one or more IP addresses or domain names, right-click and **Delete** any entries that you no longer want included on the lists.
{% endstep %}
{% endstepper %}
