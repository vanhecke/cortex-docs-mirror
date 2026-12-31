# Expire an indicator
> Expire indicators when they no longer require active monitoring or matching.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-investigation/expire-an-indicator, cortex-agentix/detect-investigate-and-respond-to-threats/threat-intel-management/indicator-investigation/expire-an-indicator

Indicators can have the Expiration Status field set to **Active** or **Expired**. When indicators expire, they still exist in Cortex, meaning they are still displayed and you can still search for them. You may want to expire an indicator to filter out less relevant issues, allowing analysts to focus on active threats. Expiring IoCs that are no longer relevant helps ensure that security systems remain focused on current threats.

[only XSIAM]

You can set up expiration in the indicator type, integration feed, or in a script. When you manually expire an indicator, this overrides indicator extraction rules set in scripts, indicator types, and feeds.

[/only]

[only AGENTIX]

You can set up expiration in the indicator type, integration feed, or in a script. For more information, see [Configure indicator expiration](../../../threat-intel-management/indicator-configuration/configure-indicator-expiration.md). When you manually expire an indicator, this overrides indicator extraction rules set in scripts, indicator types, and feeds.

[/only]

You can expire indicators using the following methods:

* In the indicator layout by clicking **Expire indicator**.
* Use the **`expireIndicators`** command to change the expiration status to **Expired** for one or more indicators. This command accepts a comma-separated list of indicator values and supports multiple indicator types. For example, you can set the expiration status for an IP address, domain, and file hash: `!expireIndicators value=1.1.1.1,safeurl.com,45356A9DB614ED7161A3B9192E2F318D0AB5AD10`.
* Use the `!setIndicator` or for multiple indicators use the `!setIndicators` command to reset the indicators' expiration value. The value can also be set to **`Never`**, so that the indicators never expire. For example, **`!setIndicators indicatorsValues=watson.com expiration=Never`**.

**Note:**
You need to run these commands in the Case or Issue War Room.
