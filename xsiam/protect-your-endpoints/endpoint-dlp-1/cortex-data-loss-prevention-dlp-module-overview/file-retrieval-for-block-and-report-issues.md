---
description: Retrieve files that triggered Block and Report data loss prevention issues.
---

# File retrieval for Block and Report issues

File retrieval returns the exact file that triggered a Block or Report data loss prevention (DLP) issue. You can retrieve the file even after the user modifies or deletes the original.

{% hint style="info" %}
**Note**

File retrieval is available on Windows and macOS endpoints running Cortex agent 9.4 and later, and requires the DLP add-on. The endpoint must be connected to Cortex to retrieve a file.
{% endhint %}

### How file retrieval works

When a file matches a data-in-motion rule with the **Block** or **Report** action, the Cortex agent saves a backup copy of that file version on the endpoint. The original file stays in place.

When you select **Retrieve File** in the DLP issue, Cortex returns the original file if it's unchanged, or the backup copy if it isn't. The Cortex agent keeps each file version separately, so every DLP issue returns the version that triggered it.

The Cortex agent keeps backup copies for up to 186 days, with a maximum of 50 versions per file path and 1,024 MB of total storage per endpoint. When a limit is reached, the oldest copies are removed first.

### Benefits

* **Complete evidence:** You can investigate an issue with the file that triggered it, even if the user changes or deletes the file afterward.
* **Accurate versions:** When several issues involve the same file, each issue returns the version that triggered it.
* **No delay to enforcement:** Saving a backup copy doesn't slow down blocking or reporting on the endpoint.

{% hint style="info" %}
**Note**

* The Cortex agent doesn't save backup copies for the **Allow** action or on agents earlier than 9.4. In these cases, you can retrieve the file only if it's still unchanged on the endpoint.
* After a backup copy is removed, you can retrieve the file only if the original is still unchanged on the endpoint.
* If saving the backup copy fails and the original file later changes, the file can't be retrieved.
{% endhint %}

For more information about DLP issues, see [Cortex DLP threat detection and issues](../configure-dlp-end-to-end/cortex-dlp-threat-detection-and-issues).
