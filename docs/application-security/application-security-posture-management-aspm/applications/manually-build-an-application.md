# Manually build an application

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Manually build an application
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/manually-build-an-application
Products: cortex-cloud, appsec
Summary: Build an application from code-side or runtime-side assets; connected assets are added automatically.
You can build your application by adding assets, starting from either the code or run side. This process covers your entire code-to-cloud journey: Code, Build, Deploy, Run. Your application is then automatically built from the assets you select on your chosen starting side, and other assets are added automatically based on their connections.

## Prerequisites

Before you begin, ensure you have connected the necessary data sources. Refer to [Onboard data sources](../../application-security/onboard-data-sources.md) for more information.

## Create an application

1. Under **Modules**, select **Application Security** → **Business Applications** (under Application Management) → **Create Applications** → **New Application**.
2. In the **Add a New Application** dialog:
   1. Provide the application details:
      * **Application Name** (required): A unique name for the application. You can't change it after you create the application
      * **Category** (required): Default - **Business Application**. You can't change it after you create the application
      * **Description**: A description of the application. Provides context for users interacting with the application
      * **Business Criticality** (required): The level of importance of the application to your organization. Default - **Medium**. Business criticality feeds issue prioritization and Urgency
      * **Business Unit**: The business unit that owns the application. Reuse an existing value exactly, including capitalization and spacing
   2. (Optional) Select **Advanced** to set operational context, owners, notification and ticketing links, and custom properties.\
      For the accepted values, defaults, and limits of every field, see reference-business-application-fields.
3. Click **Create**.
4. On the **Applications** page, add assets to your application, starting with either code or cloud assets:

### Code pane
1) Select a version control system (VCS) from the list that is displayed.
2)  Choose one or more of the following from their respective dropdown lists (multiple selections allowed): a specific VCS instance, an organization, or a repository.

    > **Note:**
> These filters are represented by icons displayed on the **Code** pane after selecting a VCS.

3)  Click **Done** (on the Code pane).

    After connecting your VCS, Prisma: Cortex automatically identifies and associates all build-time (such as source code, build scripts, Dockerfiles, CI tools), deploy (such as Kubernetes manifests, Helm charts, Terraform scripts), and runtime assets (such as running containers, virtual machines, cloud instances).

### Run pane
1. Select an option:
   * Click **Add Assets by Provider** to select a cloud service provider
   * Click **Add Assets by Tag** or optionally select **Kubernetes Namespace**, **Kubernetes Cluster**, **VPC**, **Organization** or **Resource tag** to automatically populate the application with runtime assets associated with those entities. These filters are represented by an icon displayed under **Run** (after selecting a cloud provider)
2. Select an instance of your connected provider from the list that is displayed.
3.  Click **Done** (on the Run pane).

    After connecting your cloud service provider, Cortex Cloud automatically identifies, associates and displays all Code (VCS repositories), build-time (such as source code, build scripts, Dockerfiles, CI/CD pipelines) and deploy assets (such as Kubernetes manifests, Helm charts, Terraform scripts).

4.  Click **Finish** to create the application.

    The application is displayed on both the All Applications and its dedicated asset page (business).

> **Note:** ### Note
>
> **Note:** To edit application assets, click the **Clear All** icon before clicking **Finish**. This clears all application data, allowing you to restart the application building process from the beginning.
