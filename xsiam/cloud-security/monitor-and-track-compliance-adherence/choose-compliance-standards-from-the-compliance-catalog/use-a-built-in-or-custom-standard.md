---
description: Use built-in standards or create and edit custom standards in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Use a built-in or custom standard

You can use a built-in industry standard or create a custom standard. A custom standard can be either a copy of a built-in standard or a custom standard created from scratch.

## Use a built-in standard

Cortex provides built-in industry approved regulatory compliance standards, for example **GDPR**. These standards cannot be edited or deleted, you can duplicate them to create a custom standard.

## Clone a built-in standard

To reuse and modify a built-in standard, clone the built-in industry standard:

1. In the **Standards** catalog, right-click on the built-in standard you want to edit or select <img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FY4XEarbH6eoofHx6zLlS%2Freusable-menu.png?alt=media&#x26;token=bae02a0f-56cb-4d38-acb0-9cbc5b21b741" alt="" data-size="line"> from the standard's side pane.
2. Select **Save as new**.
3. Define compliance standard metadata, including:
   1. **Name**: By default, the original built-in standard name is used with “\_copy“ is appended. You can update it if needed.
   2. **Description**: You can update the description if needed.
   3. **Select Controls**: You can select or deselect controls as needed.
4. Click **Create**.

## Create a custom standard

You can create a custom compliance standard that is tailored to your own business needs and organizational policies.

To organize controls within a custom compliance standard, you establish categories and optional sub-categories. Every control is defined as part of a specific standard and assigned to a single category within it. Sub-categories offer an additional layer of organizational structure.<br>

1. In the **Standards** catalog, click **Create Standard**.
2. Define compliance standard metadata, including:
   1. **Name**
   2. **Description** (optional)
   3. **Labels** (optional)
3. Click **Next.**
4. ​Under **Select Controls**, click **Create and Assign New Controls** to save the standard, and open the interface to create a new control for that standard.
5. The **Create New Control** wizard appears:

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FTPqNsYqubJGMeIiClega%2FCompliance-Create-New-Standard.png?alt=media&#x26;token=b4e524aa-077e-4203-8737-e83782c48cb2" alt="The screenshot shows a pop-up window with parameters for creating a new standard." height="419" width="421"><figcaption></figcaption></figure>

6. Define control metadata, including:
   1. **Category**: You can select an existing category or create a new category by typing a new category name. To add a new category, type its name. You can enter any text for categories and subcategories. We automatically trim extra spaces and save your input in title case (e.g., "my custom category" → "My Custom Category").
   2. **Sub category** (optional): You can select an existing subcategory or create a new subcategory by typing a new subcategory name. To add a new subcategory, type its name.
   3. **​Control name**: Provide a name for the control.
   4. **​Description** (optional): Provide a description.
   5. **Select custom standards**: Select one or more custom standards with which the control should be associated.
7. Click **Create** or, if you’d like to create and assign another control, click **Create and Add Another**.
8. Assign a custom detection rule to all newly created controls, as described in [#associate-a-custom-control-to-a-detection-rule](../use-a-built-in-or-custom-control#associate-a-custom-control-to-a-detection-rule "mention").

## Manage existing custom standards

Custom compliance standards can be managed from **Posture Management → Compliance → Standards Catalog.** Right click on a standard or select <img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FY4XEarbH6eoofHx6zLlS%2Freusable-menu.png?alt=media&#x26;token=bae02a0f-56cb-4d38-acb0-9cbc5b21b741" alt="" data-size="line"> from the standard's side pane to edit or delete it. You can edit all parameters of the standard and update the list of controls assigned to it.
