---
description: >-
  Investigate threat intelligence indicators, related detections, associations,
  and reports.
tags:
  - cortex-xsiam
---

# Investigate XTI indicators

The **Indicators** page lists domains, IP addresses, URLs, and file hashes.

You can access it from **Threat Management → Threat Intelligence → Indicators**.

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FvOj9WpsXupigijGd3voF%2Funknown.png?alt=media&#x26;token=9fbebbb6-869d-4d7a-8b3c-56a4744cbeba" alt="This screenshot from Cortex UI shows the XTI Indicators page listing indicators." width="563"><figcaption></figcaption></figure>

You can use this page to view data and discover relationships between specific indicators and the broader threat landscape. The main tab contains all indicators and you can also view dedicated tabs for **Domain**, **File Hash**, **IP**, and **URL** indicator types.

The widgets at the top of the page provide visualizations showing the breakdown of indicators by type, verdict, source, and associated threat objects. Click on the widget data to filter the indicator table below. If you would like to hide the widgets, click on **Hide Widgets**. You can display them again by clicking on **Show Widgets**.

### Filter the indicators

You can search and filter by various fields including indicator value, type, related threat actors, related malware families, verdict, tags, creation method, source brand, last seen, associated cases and issues, and more. You can customize the list of columns displayed if needed.

You can also use column-specific filters. For example, if you would like to view only Unit 42 indicators, you can filter for **Source Brand** equal to “Unit 42”. If you would like to view only third party indicators, you can filter for **Creation Method** equal to "Ingestion" and **Source Brand** not equal to “Unit 42”.

### View indicator details

When you select an indicator, a side pane opens, providing highlights designed for rapid tactical assessment and information about related threat actors and malware families.

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FlbWOjeAbgxD5SjjBBIlc%2FXTI-indicator-side-pane.png?alt=media&#x26;token=9613f151-e98b-4f0e-8720-436f4406e5d4" alt="This screenshot shows the XTI indicator side pane." width="563"><figcaption></figcaption></figure>

* The **Overview** tab shows highlights such as sources, description, tags, verdict (and contributing verdicts), and associated threat objects.
* The **Details** tab displays both default and custom indicator fields. Cortex manages default fields and maps similar third-party attributes to them. The remaining fields are directly populated from third-party intelligence and shown as custom fields. Consequently, indicators from first-party Unit 42 intelligence contain only default fields, while third-party indicators contain both default and custom fields.
* The **Detections** tab lists cases and issues associated with the specific indicator, including cases based on direct IOC observation and cases based on Behavioral Threat Analysis (BTA). Select a **Cases** or **Issues** grouping to view cases or issues in a tabular view.
* The **Associations** tab lists related threat actors and malware families.
* The **Reports** tab shows reports related to the indicator.

### Review indicator verdict

You can review all the contributing verdicts from different sources. To do this:

1. Navigate to the side pane of the specific indicator.
2. Position the cursor over the Verdict field until the ![](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fn6aFErGoOMUv9ApHYlck%2FScreenshot%202026-10-29%20at%202.11.12%E2%80%AFPM.png?alt=media\&token=b0f7e107-ce17-41f1-904f-788242af8925) tooltip appears next to it.
3. Click on the ![](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fn6aFErGoOMUv9ApHYlck%2FScreenshot%202026-10-29%20at%202.11.12%E2%80%AFPM.png?alt=media\&token=b0f7e107-ce17-41f1-904f-788242af8925) tooltip.
4. The **Verdict Details** information appears:

<img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FELLl8Lyl1rSsBoD7w2e1%2Funknown.png?alt=media&#x26;token=ed033891-4ce4-4f5b-8ed7-24428b7fe89d" alt="" height="287" width="624">
