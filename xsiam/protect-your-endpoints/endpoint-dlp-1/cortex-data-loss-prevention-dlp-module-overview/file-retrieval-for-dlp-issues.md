---
description: Retrieve the files that triggered data loss prevention issues.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# File retrieval for DLP issues

File retrieval lets you download the file that triggered a data loss prevention (DLP) issue, directly from the DLP issue card. Use the file to investigate the exact content that was blocked or reported.

### How file retrieval works

When you select **Retrieve file** in the DLP issue card, Cortex retrieves the file from the endpoint. Cortex checks the file against the version that triggered the issue:

* If the file is unchanged, Cortex retrieves the file.
* If the user modified the file, Cortex retrieves the modified file with a hash mismatch error.
* If the user deleted the file, the file can't be retrieved.

### Enhanced file retrieval&#x20;

Starting with Cortex agent 9.4, you can retrieve the file that triggered the issue even after the user modifies or deletes the original.

When a file triggers a DLP issue with the **Block** or **Report** action, the Cortex agent saves a backup copy of that file version in a secure location on the endpoint. The original file stays in place. If the user later modifies or deletes the original, Cortex returns the backup copy instead. The Cortex agent saves each file version separately, so each DLP issue returns the version that triggered it.

By default, the Cortex agent keeps backup copies for up to 186 days. If storage limits are reached sooner, the oldest copies are removed first. After a backup copy is removed, you can retrieve the file only if the original is still unchanged on the endpoint.<br>

For more information about DLP issues, see [View the DLP issue card panel](../configure-dlp-end-to-end/view-the-dlp-issue-card-panel).
