---
description: Setup a Transporter applet on Broker VM.
tags:
  - cortex-cloud
  - appsec
---

# Set up a Transporter applet on Broker VM

This section describes how to set up and configure a Transporter applet on a Broker VM.

## Prerequisites

* **Permissions**: To configure and manage Transporter applet settings, you must have permissions to manage **Broker Service** configurations (such as an **Instance Administrator**).
* **Custom CA certificate**: If your services use a custom or self-signed Certificate Authority (CA), you must upload a CA certificate bundle (intermediate and root CA) to the Broker VM **Trusted CA Certificate** setting. The Transporter applet has no CA certificate setting of its own. See [Configure the Broker VM settings](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/data-management/broker-vm/set-up-and-configure-broker-vm#task-1-configure-the-broker-vm-settings).

## Steps

1.  Setup a Broker VM.

    Refer to [Set up and configure Broker VM](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm) for more information.
2. Select **Settings → Configurations → Broker VMs**.
3.  Select the **Brokers tab** → **locate your Broker VM** → hover and click **+ Add** under the Apps column → **AppSec Transporter**.

    A connector for AppSec Transporter is opened.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>You cannot add a Transporter applet through <strong>Clusters</strong>.</p></div>
4. Configure the Transporter connection in the provided fields:
   * **Transporter Name** (required). Requires a unique name as you can integrate multiple applets for different integrations
5. Click **Save**.

## Verify the connection

Locate your **AppSec Transporter** applet under the **Apps** column. Click it to confirm it displays a **Connected** status.

Proceed to configure the Transporter applet on your self-managed VCS data sources instance.

## Add Connections

The broker enables multiple connections, allowing a single Transporter applet to connect to various VCS instances (such as GitHub and GitLab).

1. **Select your AppSec Transporter under the App column** → **Configure** → **Add Connection (on the redirected AppSec Transporter setup page)**.
2. Repeat **steps 4-5** and [verify the connection](#verify-the-connection).

## Manage Transporter applets

To manage Transporter applet configurations, disable connections, or deactivate an applet, navigate to the Broker VMs page. From there, select your **Appsec Transporter** under the App column.

* **Edit applet configurations**: **Select the Appsec Transporter under the App column** → **Configure**. You are redirected to the Transporter applet settings to manage its configurations
* **Disable applet connection for a single integration**:
  1. **Select the Appsec Transporter under the App column** → **Configure**.
  2.  On the Transporter applet configurations page, **click on the specific Transporter applet** → **Disable**.

      This disables the specific integration, but it can be re-enabled.
*   **Deactivate an applet** (all connections): **Select the Appsec Transporter under the App column** → **Deactivate** → **Confirm when prompted**

    All existing connections are deleted but their configurations are saved in the database. When adding a new connection, you'll be prompted if you want to reuse previous configurations.
