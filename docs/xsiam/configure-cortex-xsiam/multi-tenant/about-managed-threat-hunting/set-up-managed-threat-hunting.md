# Set up Managed Threat Hunting

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Multi-Tenant > About managed threat hunting > Set up Managed Threat Hunting
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/multi-tenant/about-managed-threat-hunting/set-up-managed-threat-hunting
Products: cortex-xsiam
Summary: Set up Cortex XSIAM Managed Threat Hunting by approving tenant pairing and configuring notification emails for threat reports and inquiries.
To get started with Managed Threat Hunting:

1. Open the Cortex XSIAM tenant and approve the pairing request sent to your tenant.
   1. Navigate to **Notifications** and locate the **Request for Pairing** notification.
   2.  Select **Approve** and then **Yes** to confirm.

       After the request is approved, Cortex XSIAM displays the Managed Threat Hunting label at the top of the page.
2. Configure notification emails for the impact reports and threat inquiries you want to send.
   1. Select Settings → Configurations → **Managed Services**.
   2. Enter one or more email addresses to which you want to send reports and inquires and **ADD** each one.
   3. **Save** your changes.
3. Test the email, by going to your defined email address mailbox, and locate the **Welcome to the Palo Alto Networks Cortex XSIAM Managed Threat Hunting Service** email. If you did not receive the email, contact Customer Support.
4.  (Optional) If desired, forward Managed Threat Hunting alerts to external sources such as email or slack from the Settings → Configurations → General → **Notifications** page.

    This forwards the alert and the detailed report in a PDF format.
