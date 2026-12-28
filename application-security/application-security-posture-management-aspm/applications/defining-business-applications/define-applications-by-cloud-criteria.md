---
description: >-
  Create one application per cloud tag key-value combination within a single
  cloud provider.
tags:
  - cortex-cloud
  - appsec
---

# Define applications by cloud criteria

Cloud Criteria group assets by one or more tag keys within a single cloud provider. Each unique tag key-value combination produces one application.

#### Single-provider scope

Each cloud Criteria is confined to a single cloud provider (such as AWS, GCP, or Azure). By default, assets with the same tag values in different accounts of that provider become one application. To create one application per account instead, turn off **Unify applications across accounts in this provider** in the **Define Criteria** step. For a multi-cloud environment, create a separate cloud Criteria for each provider.

#### Tag-driven metadata

Cloud Criteria support tag-sourced application metadata. The engine reads the application name, business criticality, business owner, and business unit from configured tag keys.

You can create Code Criteria using two available workflows: the tenant UI or the [API](manage-criteria-via-the-public-api). The steps below outline the tenant UI workflow.

## Prerequisites

Review the [](<> "mention") before creating Cloud Criteria.

## Create applications with cloud Criteria

1. Under **Modules**, select **Application Security** → **Application Management** → **Business Applications** → **Create Applications** → **New Criteria**.
2. Configure the **General** step.
   1.  Select **Cloud** as the Criteria type.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>A single Criteria is strictly locked to one cloud provider at a time. Cortex. You cannot mix assets from different cloud vendors into the same Criteria.</p></div>
   2. Provide a unique Criteria name (required) and description.
   3. Click **Next**.
3.  Configure the **Define Criteria** step of the wizard.

    Select the organizational tags you will use for automatic asset grouping on this step, which displays **one provider tile per cloud provider that has at least one connected account**. Each tile shows the provider icon, name, and an account count badge. If only one cloud provider has connected accounts, that tile is selected automatically. If two or more providers are connected, the tiles appear side by side, but only one can be selected.

    1.  Select a cloud provider tile: AWS, GCP, or Azure.

        Only providers with at least one connected account are selectable. The first available provider is auto-selected when the step loads.

        Cortex Cloud automatically retrieves all available tag keys from that provider.
    2.  Select the organizational tags you will use for automatic asset grouping.

        * **Selection limit**: Select between one and five tags
        * **Provider and Account scope**:
          * **Grouping logic**: When multiple tags are selected, an `AND` condition is applied. Only assets that contain **all** the chosen tag keys will be included in the resulting application. For example, selecting the tag keys **service** and **environment** produces one application per unique pair of tag values (**service**, **environment**) found in that account
          * **Asset eligibility**: An asset participates in grouping only if it carries values for all selected tag keys. Assets missing one or more of your selected tag keys will be excluded from automatic grouping

        <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><ul><li><strong>One provider per Criteria</strong>: Cloud Criteria cannot cross provider types. By default, a Criteria unifies applications across the accounts of its provider (see the next step). To cover a multi-cloud estate (such as both AWS and GCP), create a separate Cloud Criteria for each provider</li><li><strong>Kubernetes (K8S) labels</strong>: Labels are only available as Criteria tag keys if your managed service (such as EKS, GKE, or AKS) exposes them as tags on the underlying cloud resources. If a label is not visible on the cloud resource, Criteria cannot use it. To verify available labels, check the cloud asset's tag list in Cortex Cloud.</li><li><strong>Validation errors</strong>: You cannot create a duplicate Criteria. If you select a provider and tag key combination that matches an existing Criteria, validation will fail</li></ul></div>
    3. Optional: Set **Unify applications across accounts in this provider** \[UNCONFIRMED]. The setting is on by default.
       * **On**: Assets with the same tag values in different accounts of the provider become one application.
       * **Off**: Cortex Cloud creates one application per account. Turn it off when accounts with different criticality, such as production and non-production, share tag values. Turning it off increases the application count.
    4. Click **Next**.
4. Configure the **Metadata** step.
   1. **Map application metadata**: Map existing cloud tags to the application metadata fields below. This ensures that each automatically created application inherits the required security and business context from its grouped assets, reducing the need for manual updates after creation.
      *   **Application Name**: Specifies which tag key should be used to derive the application name ( for example, if you specify **app-name** as the source tag, applications will be named based on values found in the app-name tag)

          <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Application names must be unique. If two applications resolve to the same name (for example, two tag combinations both produce <strong>checkout</strong>), the engine appends a UTC timestamp suffix to the second one, for example, <strong>checkout_05_31_26_07:42:18</strong>, so it can be saved.</p></div>
      * **Business Criticality**: Determines which tag key contains business criticality information (such as `criticality`). How it works: Extracts criticality levels (Critical, High, Medium, Low) from the specified tag and assigns the highest criticality level found across assets. Cloud Metadata sets criticality from a tag, and Medium applies only when the tag has no value
      * **Business Owner**: Map to a tag key which contains business owner information, allowing you to define the entity responsible for the application (such as `owner`)
      * **Business Unit**: Map to a tag key containing business unit information by defining the relevant department within the organization that uses or owns the application (such as `org`)
   2. Select **Next**.
5. In **Review & Confirm**, review the applications that the Criteria will create:
   1. Wait for the preview to finish generating. If **Couldn't generate preview** appears, select **Retry**.
   2. Read **New applications will be created** together with **Tenant usage (including new)**. If the projected total exceeds the tenant application limit, you cannot create the Criteria. Select **Back** and narrow the tag selection.
   3. In the preview table, confirm that each row under **Application Name** has the **Accounts**, **Tags**, and **Sample Assets** you expect. Use the filter to find a specific application.
   4. If the count is higher or lower than expected, select **Back** to **Define Criteria** and check the **Unify applications across accounts in this provider** setting. It is on by default.
   5.  Select **Create&#x20;**_**N**_**&#x20;applications**.

       The configured values are assigned to their corresponding application fields, creating the criteria set and ensuring that mapped metadata is applied to all matching assets. The engine evaluates matching cloud resources and enriches each generated application with its connected assets to reflect the full Code-to-Cloud context.

#### Code-to-Cloud mapping

Applications automatically link to related code assets (such as repositories, branches, and pipelines). This delivers a unified Code-to-Cloud view across policies, Urgency, and the Applications page. For more information on Code-to-Cloud, refer to [code-to-cloud](../../../code-to-cloud/code-to-cloud "mention").

### Verification

On the **Business Applications** page, confirm the success notification is displayed, and that the newly created applications, based on the defined criteria, are displayed in the list. You may need to wait some time for the applications to populate, especially for large applications gathering substantial data. The created applications should match the preview by name and grouping. Each one can contain more assets than the preview showed, because connected Code-to-Cloud assets are added during creation.
