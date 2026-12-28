---
description: >-
  Link your Cortex Cloud tenant to Prisma Cloud before migrating configurations
  with Upgrade Helper.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Link Cortex Cloud to Prisma Cloud

To link your Cortex Cloud tenant to a Prisma Cloud tenant, first obtain the **Access Key** from Prisma Cloud, and then paste it in the **Link Tenant** section of the Upgrade Helper to establish the link.

### Obtain the Prisma Cloud tenant access key

1. Log in to your Prisma Cloud tenant as an administrator.
2. Go to **Settings** → **Enterprise Settings** .
3. Click **Generate Token** in the **Cortex Cloud Tenant Linking** section.
4. Copy the **Access Key**.

### Link from Cortex Cloud

1. Log in to Cortex Cloud as an administrator.
2. Navigate to **Settings** → **Configurations** → **Upgrade Helper**.
3. Click **Create Link** in the **Link Tenant** section.
4. Enter the Prisma Cloud **Access Key**.
5. Review the details of the Prisma Cloud tenant, such as Tenant Name, Tenant ID, and Region.
6. Click **Connect**.
