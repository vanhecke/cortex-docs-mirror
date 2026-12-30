# About managed threat hunting

Path: Cortex XDR Documentation > Onboard Cortex XDR > Multi-Tenant > About managed threat hunting
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/multi-tenant/about-managed-threat-hunting
Products: cortex-xdr
Summary: Understand how Managed Threat Hunting can help your organization.
Cortex XDR provides the Managed Threat Hunting service as an add-on security service. To use Managed Threat Hunting, you must purchase a Managed Threat Hunting license and have a license with a minimum of 500 endpoints.

Managed Threat Hunting augments your security by providing 24/7, year-round monitoring by Palo Alto Networks threat researchers and Unit 42 experts. The Managed Threat Hunting teams proactively safeguard your organization and provide threat reports for critical security incidents and impact reports for emerging threats that provide an analysis of exposure in your organization. In addition, the Managed Threat Hunting team can identify incidents and provide in-depth review of related threat reports.

### **Set up Managed Threat Hunting**

To get started with Managed Threat Hunting:

1. Open the Cortex XDR tenant and approve the pairing request sent to your tenant.
   1. Navigate to **Notifications** and locate the **Request for Pairing** notification.
   2.  Select **Approve** and then **Yes** to confirm.

       After the request is approved, Cortex XDR displays the Managed Threat Hunting label at the top of the page.
2. Configure notification emails for the impact reports and threat inquiries you want to send.
   1. Select Settings → Configurations → **Managed Services**.
   2. Enter one or more email addresses to which you want to send reports and inquires and **ADD** each one.
   3. **Save** your changes.
3. Test the email, by going to your defined email address mailbox, and locate the **Welcome to the Palo Alto Networks Cortex XDR Managed Threat Hunting Service** email. If you did not receive the email, contact Customer Support.
4.  (Optional) If desired, forward Managed Threat Hunting alerts to external sources such as email or slack from the Settings → Configurations → General → **Notifications** page.

    This forwards the alert and the detailed report in a PDF format.

### **Investigate Managed Threat Hunting reports**

The Managed Threat Hunting team proactively scans, identifies, and analyzes your Cortex XDR tenant for possible threats and creates detailed threat and impact reports to help you track and manage your Cortex XDR data.

Cortex XDR displays the reports in a dedicated page that allows you to investigate and communicate with your Managed Threat Hunting team. When a new report is sent, MTH send a notification to your Notification Center. **MTH** type notifications will appear at the top of your notification list and offer the following options:

* **Open**—Pivot to report in the **Managed Threat Hunting** table.
* **Dismiss**—Delete the notification from your **Notifications** list.

> **Note:** ### Note
>
> **Note:** The MTH page is available for users with the Managed Threat Hunting license and have the necessary permission to view and triage alerts and incidents in Cortex XDR.

To investigate your reports:

1.  In the Cortex XDR console, select **MTH**.

    The Managed Threat Hunting page displays a side-by-side view of all your reports and their corresponding report details and communication.
2.  In the left-pane, select the report you want to investigate. You can sort the list according to the report **Type**, **Insert Time**, or **Severity**, and use the search bar to help you locate reports.

    After selecting a report, the right-pane view displays a summary of the Managed Threat Hunting findings along with an attachment of the complete report.
3.  In the right-pane, investigate the report findings and add your comments.

    The comments are a way for you to communicate directly with the Managed Threat Hunting without the need to send separate emails. When you post a comment, the Managed Threat Hunters team is notified and can see and reply to your comments. Comments are listed chronologically and are visible to all the Cortex XDR tenant users with access to the MTH page and the Managed Threat Hunting team. You can attach up to ten PDF or image format files with a maximum of 10MB per file in each comment. Editing and deleting a comments is available only on comments you wrote.
