---
description: >-
  Copy supported Prisma Cloud content and configurations into Cortex Cloud
  during an Upgrade Helper migration.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Copy content

After you successfully link your Cortex Cloud tenant to your Prisma Cloud tenant, you can choose content items to copy. You can either copy all supported content (recommended) or select specific items to copy.

![upgrade-helper-new.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-024ac08e1900b70443b3f3fb97f72b58c4ea45ef%2F6e50ca20189204a13bb92e7519f6fc73fc3a2bcba0821e8f60b8c662a9f7ad7a.png?alt=media)

### How to copy selected content

1. In your Cortex tenant, navigate to **Settings** → **Configurations** → **Upgrade Helper**.
2. Select the checkbox next to the item you want to copy and click **Copy Selected**.
3.  Review the message and if you are ready to proceed, click **Proceed with Copy**.

    The **Copy content started successfully** message is displayed.

    Upon successful completion, a message shows the number of items that were copied from the Prisma Cloud tenant.
4. Click **View Log** to view the error messages (info and warning). The log shows records that were not copied.You can also export the log.
