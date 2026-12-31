# How to disable and enable data patterns in Data Classification
> Enable or disable data patterns in Cortex Data Classification.
Applies to: XSIAM CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/cloud-security/cortex-cloud-data-classification/how-to-disable-and-enable-data-patterns-in-data-classification, cortex-cloud-posture-management/cortex-cloud-data-classification/how-to-disable-and-enable-data-patterns-in-data-classification, cortex-cloud-runtime-security/cortex-cloud-data-classification/how-to-disable-and-enable-data-patterns-in-data-classification, data-security-documentation/data-security/data-classification/how-to-disable-and-enable-data-patterns-in-data-classification

[only XSIAM]

**Note:**
Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license. If you have the Endpoint DLP add-on, Data Classification is automatically available.

[/only]

### Disable data patterns

You can disable data patterns that you do not require. Disabled data patterns are not searched for in new scans. Existing results on past scans do not change.

[only XSIAM CLOUD-PM CLOUD-RT]

**Note:**
Disabling data patterns can cause changes in your data profile results and stop detection of these data patterns.

[/only]

[only DSPM]

**Note:**
**Note:** Disabling data patterns can cause changes in your data profile results and stop detection of these data patterns.

[/only]

1. In the lower left part of the screen, click **Settings** → **Configurations** → **Data Classification** → **Data Patterns**.
2. Right-click the rows of the data patterns you want to disable, and in the context menu, select **Disable**.
3. In the **Disable Data Pattern** screen, click **Yes** to disable the data pattern or patterns that you selected, or click **No** to cancel. If you click **Yes**, the data pattern will be disabled and appear grayed out. You can enable it again if required, as described below.

### Enable data patterns

You can enable data patterns after they have been disabled. Once enabled, new scans classify these data patterns and the results are then visible in all relevant modules.

1. Right-click the rows of the disabled data patterns that you want to enable, and in the context menu, click **Enable**.
2. In the **Enable Data Pattern** screen, click **Yes** to enable the data pattern or patterns that you selected, or click **No** to cancel.

[only XSIAM CLOUD-RT]

**Note:**
For more information about data patterns in data classification, see What is Cortex Data Classification?.

[/only]

[only CLOUD-PM]

**Note:**
For more information about data patterns in data classification, see [What is Cortex Cloud Data Classification?](../../cortex-cloud-data-classification/cortex-cloud-data-classification.md).

[/only]

[only DSPM]

**Note:**
**Note:** For more information about data patterns in data classification, see [What is Cortex Data Classification?](../../data-security/data-classification/what-is-cortex-data-classification.md).

[/only]
