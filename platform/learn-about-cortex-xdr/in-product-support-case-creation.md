# In-product support ticket creation
> Open a support ticket directly in Cortex and record your console to capture your issues and have the ticket handled efficiently.
Applies to: XDR CLOUD-PM CLOUD-RT AGENTIX
Other versions: XSIAM `../learn-about-cortex-xsiam/in-product-support-case-creation.md`
src: cortex-xdr/learn-about-cortex-xdr/in-product-support-case-creation, cortex-cloud-posture-management/get-started/in-product-support-case-creation, cortex-cloud-runtime-security/get-started/in-product-support-case-creation, cortex-agentix/reference-and-developer-docs/troubleshoot/in-product-support-case-creation

[only XDR CLOUD-PM CLOUD-RT]

To simplify the process of creating a support ticket, you can open a support ticket directly in Cortex. Opening the ticket in Cortex allows all of the relevant context to be included, such as the option to record the console and upload relevant logs. When relevant, Cortex will create and send the agent tech support file (TSF) for the endpoint you select. All relevant data about your tenant is logged and included in the support ticket, including license details. Using the **Submit Support Ticket** wizard makes it easier for you to include all of the necessary details and log files while first submitting your support ticket, thereby enabling the support team to solve it more quickly and easily.

**Note:**
### TIP

If you have the Cortex Agentic Assistant enabled, when you click **Help**, you have two options: **Documentation Portal** and **Initiate Support Request**. If you select **Initiate Support Request,** the **Help Center** agent opens to provides assistance with finding relevant documentation, troubleshooting, and creating a support ticket. After your first prompt to the **Help Center** agent, you can also click **Submit support ticket** from above the chat. If you click **Submit Support Ticket**, you are brought directly to the **Submit Support Ticket** wizard.\
\
If you do not have the Cortex Agentic Assistant enabled, when you click **Help**, you have two options: **Documentation Portal** and **Initiate Support Request**. If you select **Initiate Support Request,** you are brought directly to the **Submit Support Ticket** wizard.

[/only]

[only AGENTIX]

To simplify the process of creating a support ticket, you can open a support ticket directly in Cortex AgentiX. Opening the ticket in Cortex AgentiX allows all of the relevant context to be included, such as the option to record the console and upload relevant logs. All relevant data about your tenant is logged and included in the support ticket, including license details. Using the **Submit Support Ticket** wizard makes it easier for you to include all of the necessary details and log files while first submitting your support ticket, thereby enabling the support team to solve it more quickly and easily.

**Note:**
### TIP:

When you click **Help**, you have two options: **Documentation Portal** and **Initiate Support Request**. If you select **Initiate Support Request,** the **Help Center** agent opens to provides assistance with finding relevant documentation, troubleshooting, and creating a support ticket. After your first prompt to the **Help Center** agent, you can also click **Submit support ticket** from above the chat. If you click **Submit Support Ticket**, you are brought directly to the **Submit Support Ticket** wizard.

[/only]

To use the embedded support ticket feature, you must have a user account in the Customer Support Portal, and your Cortex user must be granted the **Help** permission in Cortex Gateway.

[only XDR]

1. From Cortex XDR, select **Help** → **Submit Support Ticket**.
2.  In the **Submit Support Ticket** wizard, enter the requested ticket information. Be precise when indicating the impact of the issue. When an issue is critical, you will be asked to input the most critical information so that support can understand the issue and start addressing it immediately.

[/only]

[only CLOUD-PM CLOUD-RT]

1. From Cortex, select **Help** → **Initiate Support Request**.
2.  In the **Submit Support Ticket** wizard, enter the requested ticket information. Be precise when indicating the impact of the issue. When an issue is critical, you will be asked to input the most critical information so that support can understand the issue and start addressing it immediately.

[/only]

[only AGENTIX]

1. Select **Help** → **Initiate Support Request**.
2.  In the **Submit Support Ticket** wizard, enter the requested ticket information. Be precise when indicating the impact of the issue. When an issue is critical, you will be asked to input the most critical information so that support can understand the issue and start addressing it immediately.

[/only]

### Note
When opening a support ticket through the Customer Support Portal, you need to manually select Cortex as the product. While there may be discrepancies between the categories in this wizard and the Customer Support Portal process, that's because this wizard is designed specifically to focus on options relevant to Cortex.

[only XDR CLOUD-RT]

3.  When the issue you are opening a support ticket for is related to the agent, you can select the relevant endpoint. If you select the endpoint, Cortex will create and send the TSF for the agent you selected, when possible.

### Note
Selecting an endpoint from the endpoint table and retrieving TSF requires full **Retrieve Endpoint Data** permissions under **Endpoint Administration**.

4. To provide more context for your support ticket, you can record the Cortex console directly from the support ticket wizard. If you choose to record the console, you can also opt to have the HAR file generated and sent to further assist support in solving the ticket. To record the console, select **Record Console**. To submit your support ticket without recording the console, select **Skip**.
5.  If you choose to record the console, your browser may prompt you for permission for Cortex to see the contents of the tab. To allow recording, select **Allow**. You can now recreate the issue in your Cortex environment and all of your actions are recorded. The console recording and HAR file generation only take place within the context of the browser tab that Cortex is running in. When you are ready to stop recording, select **Stop Sharing**.

[/only]

[only CLOUD-PM AGENTIX]

3. To provide more context for your support ticket, you can record the Cortex console directly from the support ticket wizard. If you choose to record the console, you can also opt to have the HAR file generated and sent to further assist support in solving the ticket. To record the console, select **Record Console**. To submit your support ticket without recording the console, select **Skip**.
4.  If you choose to record the console, your browser may prompt you for permission for Cortex to see the contents of the tab. To allow recording, select **Allow**. You can now recreate the issue in your Cortex environment and all of your actions are recorded. The console recording and HAR file generation only take place within the context of the browser tab that Cortex is running in. When you are ready to stop recording, select **Stop Sharing**.

[/only]

    If you wish to recreate the recording, you must first delete the existing console recording by clicking the **x** symbol next to the **Console Recording**. Then select **Record Console**.

### Note
Console recordings cannot exceed 10 minutes. The current recording time is displayed at the top of the window.

[only XDR CLOUD-RT]

6.  To submit the support ticket, click **Submit Support Ticket**.

[/only]

[only CLOUD-PM]

5.  To submit the support ticket, click **Submit Support Ticket**.

[/only]

[only AGENTIX]

5.  To submit the support ticket , click **Submit Support Ticket**.

[/only]

    While the ticket attachments are uploading, do not refresh or navigate away from Cortex until you get a notification in the Notification Center that uploading is complete. In the meantime, you can close this wizard and continue working in Cortex.

    Once the support ticket is created successfully, the support ticket number is displayed and you will receive an email notification from Palo Alto Networks Support. You can manage the support ticket and monitor its progress in the Customer Support Portal.
