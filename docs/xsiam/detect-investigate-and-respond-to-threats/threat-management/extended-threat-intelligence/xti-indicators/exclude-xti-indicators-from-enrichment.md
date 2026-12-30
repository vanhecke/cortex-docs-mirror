# Exclude XTI indicators from enrichment

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Extended Threat Intelligence > XTI indicators > Exclude XTI indicators from enrichment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/exclude-xti-indicators-from-enrichment
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/xti-indicators/exclude-xti-indicators-from-enrichment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/exclude-xti-indicators-from-enrichment
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/extended-threat-intelligence/xti-indicators/exclude-xti-indicators-from-enrichment
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex AgentiX
Products: cortex-xsiam
Summary: Configure exclusion lists to prevent XTI indicators from enrichment.

You can exclude XTI indicators from enrichment by adding them to an exclusion list. Indicators listed in exclusion rules may be extracted/discovered from issues, but will not be enriched by any intel sources, including Unit 42.

From the **Exclusion List** page available from **Settings → Configurations → Threat Intelligence**, you can view the list of excluded indicators, add an indicator to the exclusion list, or define indicator values to be excluded using a regular expression (regex) or CIDR.

> **Note:** If you are using Threat Intelligence Management (TIM), you can also navigate to **Settings → Configurations → Object Setup → Indicators → Exclusion List** to configure exclusion lists for XTI indicators. The exclusion lists configured on this page apply to TIM and XTI indicators.

To add a new indicator to an exclusion list:

1. Navigate to **Settings → Configurations → Threat Intelligence → Exclusion List**.
2. Click on **New excluded indicator**.
3. Provide the following information:
   1. **Value**: Add the indicator value. For example, “demisto.com” for a domain. Ensure you are using the correct syntax when defining the values for your exclusion lists.
   2.  (Optional) **Use Regex**: Select whether to use Regex. A regular expression allows you to match character patterns in a string. The following example would identify "www.demisto.com": _\[A-Za-z0-9!@#$%\\.&]\*demisto\[A-Za-z0-9!@#$%\\.&]\*_

       Classless inter-domain routing (CIDR) enables you to define a range of IP addresses. For example, the IPv4 block 192.168.100.0/22 represents the 1024 IPv4 addresses from 192.168.100.0 to 192.168.103.255.
   3. (Optional) **Reason**: Add a reason as to why you are excluding the indicator.
   4. (Optional) **Select Indicator Type**: Choose every XTI indicator type to be excluded. The dropdown menu includes all indicator types supported across XTI and TIM. For XTI, select any combination of the following: **Domain, File SHA-256, IP, URL**.
4. Click on **Exclude it** to save the excluded indicator.
