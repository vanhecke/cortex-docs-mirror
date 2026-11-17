---
description: Retrieve the files that triggered data loss prevention issues.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# File retrieval for DLP issues

File retrieval returns the exact file that triggered a data loss prevention (DLP) issue. You can retrieve the file even after the user modifies or deletes the original.

{% hint style="info" %}
**Note**

File retrieval is available on Windows and macOS endpoints running Cortex agent 9.4 and later, and requires the DLP add-on. The endpoint must be connected to Cortex to retrieve a file.
{% endhint %}

### How file retrieval works

When a file triggers a DLP issue, the Cortex agent saves a backup copy of that file version on the endpoint. The original file stays in place.

When you select **Retrieve file** in the DLP issue card, Cortex returns the original file if it's unchanged. If the user modified or deleted the file, Cortex returns the backup copy that the Cortex agent saved when the issue was raised. The Cortex agent keeps each file version separately, so every DLP issue returns the version that triggered it.

By default, the Cortex agent keeps backup copies for up to 186 days, with a maximum of 50 versions per file path and 1,024 MB of total storage per endpoint. When a limit is reached, the oldest copies are removed first.

{% hint style="info" %}
**Notes**

* Agents earlier than 9.4 don't save backup copies. On these agents, you can retrieve only the current file on the endpoint. If the file was modified, Cortex retrieves the modified file with a hash mismatch error. If the file was deleted, it can't be retrieved.
* After a backup copy is removed, you can retrieve the file only if the original is still unchanged on the endpoint.
* If saving the backup copy fails and the original file later changes or is deleted, the file can't be retrieved.
{% endhint %}

For more information about DLP issues, see [View the DLP issue card panel](../configure-dlp-end-to-end/view-the-dlp-issue-card-panel).
