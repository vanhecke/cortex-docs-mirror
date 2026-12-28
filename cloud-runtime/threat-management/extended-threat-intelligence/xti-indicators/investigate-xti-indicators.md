---
description: >-
  Investigate threat intelligence indicators, related detections, associations,
  and reports.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Investigate XTI indicators

The **Indicators** page lists domains, IP addresses, URLs, and file hashes.

You can access it from **Threat Management → Threat Intelligence → Indicators**.

<figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-ec02eb27d1943d409a37d6cf23e13cfed701b43a%2Fxti-indicators.png?alt=media" alt="This screenshot from Cortex UI shows the XTI Indicators page listing indicators." width="563"><figcaption></figcaption></figure>

You can use this page to view data and discover relationships between specific indicators and the broader threat landscape. The main tab contains all indicators and you can also view dedicated tabs for **Domain**, **File Hash**, **IP**, and **URL** indicator types.

The widgets at the top of the page provide visualizations showing the breakdown of indicators by type, verdict, source, and associated threat objects. Click on the widget data to filter the indicator table below. If you would like to hide the widgets, click on **Hide Widgets**. You can display them again by clicking on **Show Widgets**.

### Filter the indicators

You can search and filter by various fields including indicator value, type, related threat actors, related malware families, verdict, tags, creation method, source brand, last seen, associated cases and issues, and more. You can customize the list of columns displayed if needed.

You can also use column-specific filters. For example, if you would like to view only Unit 42 indicators, you can filter for **Source Brand** equal to “Unit 42”. If you would like to view only third party indicators, you can filter for **Creation Method** equal to "Ingestion" and **Source Brand** not equal to “Unit 42”.

### View indicator details

When you select an indicator, a side pane opens, providing highlights designed for rapid tactical assessment and information about related threat actors and malware families.

<figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-71dfe2c8bf122022c81ce020f45bdd7ed8cfcb74%2FXTI-indicator-side-pane.png?alt=media" alt="This screenshot shows the XTI indicator side pane." width="563"><figcaption></figcaption></figure>

* The **Overview** tab shows highlights such as sources, description, tags, verdict (and contributing verdicts), and associated threat objects.
* The **Details** tab displays both default and custom indicator fields. Cortex manages default fields and maps similar third-party attributes to them. The remaining fields are directly populated from third-party intelligence and shown as custom fields. Consequently, indicators from first-party Unit 42 intelligence contain only default fields, while third-party indicators contain both default and custom fields.
* The **Detections** tab lists cases and issues associated with the specific indicator, including cases based on direct IOC observation and cases based on Behavioral Threat Analysis (BTA). Select a **Cases** or **Issues** grouping to view cases or issues in a tabular view.
* The **Associations** tab lists related threat actors and malware families.
* The **Reports** tab shows reports related to the indicator.

### Review indicator verdict

You can review all the contributing verdicts from different sources. To do this:

1. Navigate to the side pane of the specific indicator.
2. Position the cursor over the Verdict field until the ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-52fd5624d8f59488e63dea502c972e1f0172d57e%2Fview-icon.png?alt=media) tooltip appears next to it.
3. Click on the ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-52fd5624d8f59488e63dea502c972e1f0172d57e%2Fview-icon.png?alt=media) tooltip.
4. The **Verdict Details** information appears:

<img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-d42cd75e1521f500a2dd9fa08c9163c01faa368f%2Funknown%20(13).png?alt=media" alt="" height="287" width="624">
