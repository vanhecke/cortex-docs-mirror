# Configure indicator expiration

Path: Cortex AgentiX Documentation > Detect, Investigate, and Respond to Threats > Threat Intel Management > Indicator configuration > Configure indicator expiration
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/threat-intel-management/indicator-configuration/configure-indicator-expiration
Products: cortex-agentix
Summary: Configure default indicator expiration settings in Cortex AgentiX.
Indicators can have the Expiration Status field set to **Active** or **Expired**, which is determined by the **Expiration** field. When indicators expire, they still exist in Cortex AgentiX, meaning they are still displayed, and you can still search for them. A job that runs daily checks for newly expired indicators and updates the **Expiration Status** field.

When indicators expire, the expiration status and expiration fields are updated. You can use it to take actions based on indicator expiration. For more information, see [Indicator field trigger scripts](customize-indicator-fields-and-types/create-an-indicator-field/indicator-field-trigger-scripts.md).

You can set the default expiration method for indicators either to never expire or to expire after a specific period. The default expiration method is set by the indicator type. For more information, see [Indicator type profile](customize-indicator-fields-and-types/create-an-indicator-type/indicator-type-profile.md).

The following table shows the hierarchy by which indicators are expired.

- Manual: `!setIndicators indicatorsValues=watson.com expiration=Never`
- Manual: `!setIndicators indicatorsValues=watson.com expiration=2006-01-02T15:04:05Z`
- Feed integration: An indicator was initially fetched by Feed A, then by Feed B.
- Feed integration: Both feeds have the same reliability.
- Feed integration: Feed B's indicators are set to expire When removed from the feed.
- Feed integration: Feed B is now disabled.
- Indicator type: The expiration method (interval or never) is defined according to indicator type, which applies to all indicators of this type. This is the default expiration method for an indicator.
