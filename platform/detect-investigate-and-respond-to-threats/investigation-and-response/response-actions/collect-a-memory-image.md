# Collect a memory image
> Collect endpoint memory images in Cortex for forensic investigation and analysis.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/collect-a-memory-image, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/response-actions/collect-a-memory-image, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/response-actions/collect-a-memory-image

[only XSIAM]

**Note:**
This functionality requires a Forensics add-on license.

[/only]

[only XDR CLOUD-RT]

**Note:**
### Notice

This functionality has the following license requirements:

* Forensics add-on license.

[/only]

Certain forensic artifacts exist only in the computer’s memory, such as volatile data created by running processes. The **Memory Collection** option enables Cortex to capture the memory of a Windows endpoint. After the memory image has been captured from the Cortex endpoint, the image is available to download. Use the image to perform a full analysis using industry-standard tools.

### How to collect a memory image

[only XSIAM]

1. From the **Action Center** select **Run Action** → **Memory Collection**.
2. Select the target Windows endpoint from which you want to collect the memory image (only one endpoint at a time). Click **Next**.
3.  Review the summary and initiate the action.

[/only]

[only XDR CLOUD-RT]

1. From the **Action Center** select New Action → **Memory Collection**.
2. Select the target Windows endpoint from which you want to collect the memory image (only one endpoint at a time). Click **Next**.
3.  Review the summary and initiate the action.

[/only]

    A summary of the memory collection action is displayed. If you need to change your settings, click **Back**. If all the details are correct, click **Done**. The **Memory Collection** action is added to the **Action Center**.
4.  Review the collection results.

    In the **Action Center**, you can monitor the action progress in real-time and view the status for the target endpoint. For a detailed view of the results, right-click the action and select **Additional data**. Cortex displays the action, timestamp, and real-time status of the action on the target endpoint.
5.  Download the file of the image.

    In the **Detailed Results - Memory Collection** screen, right-click the action and select **Download files**.

    The file is downloaded to the local computer.
