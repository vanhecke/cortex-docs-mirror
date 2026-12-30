# Delete and exclude indicators

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Threat Intel Management > Indicator investigation > Delete and exclude indicators
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-investigation/delete-and-exclude-indicators
Products: cortex-xsiam
Summary: Delete unwanted indicators or exclude them from future ingestion and enrichment.
Indicators added to an exclusion list are disregarded by the system and are not created or involved in automated flows such as indicator extraction. You can still manually enrich IP addresses and URLs that are on the exclusion list, but the results are not posted to the War Room.

Add indicators to the exclusion list either in the **Indicators** table or in the **Exclusion List** page.

Delete and exclude indicators in the Indicators table

Select one or more indicators from the **Indicators** table and click the **Delete and Exclude** button. The indicators are deleted from the **Indicators** table and added to the exclusion list. You can associate these indicators with one or more indicator types.

If you delete the indicator it is removed from Cortex XSIAM. This option should be used mainly for correcting errors in ingestion, and not as part of your regular workflow.

Add indicators in the Exclusion List page

From the **Exclusion List** page, you can view the list of excluded indicators, add an indicator to the exclusion list, or define indicator values to be excluded using a regular expression (regex) or CIDR.

1. Select Settings → Configurations → Object Setup → Indicators → **Exclusion List** → **New excluded indicator**.
2.  Add the indicator value. For example, example.com (for a domain).

    > **Warning:**
> CautionEnsure you are using the correct syntax when defining the values for your exclusion lists.

3.  Select whether to use Regex.

    A regular expression enables you to identify a sequence of characters in an unknown string. The following example would identify www.demisto.com: **`[A-Za-z0-9!@#$%\.&]*demisto[A-Za-z0-9!@#$%\.&]*`**.

    Classless inter-domain routing (CIDR) enables you to define a range of IP addresses. For example, the IPv4 block 192.168.100.0/22 represents the 1024 IPv4 addresses from 192.168.100.0 to 192.168.103.255.
4. Add a reason as to why you are excluding the indicator.
5. Add the indicator types that apply.
6. Save the excluded indicator.

**Exclusion list examples**

- Domain, URLs, and subdomains: Value: Subdomains and URLs. Example: **.example.com**
- Domain, URLs, and subdomains: Select **Use Regex**.
- Domain, URLs, and subdomains: Do not select any indicator types.
- Domain, URLs, and subdomains: Value: The specific domain. Example: **example.com**
- Domain, URLs, and subdomains: **Do NOT** select **Use Regex**.
- Domain, URLs, and subdomains: Do not select any indicator types.
- Subdomain (and URLs) specifically: Value: Subdomains and URLs. Example: **.example.com**
- Subdomain (and URLs) specifically: Select **Use Regex**.
- Subdomain (and URLs) specifically: Do not select any indicator types.
- Specific domain only: Value: The specific domain. Example: **example.com**
- Specific domain only: **Do NOT** select **Use Regex**.
- Specific domain only: Select indicator type: **Domain**.
- URL with wildcards: Value: The URL with wildcard added at the end. Example: **http://examplesub.example.com**
- URL with wildcards: Select **Use Regex**.
- URL with wildcards: Select indicator type: **URL**.
- Specific URL: Value: The specific URL. Example: **http://examplesub.example.com/myexample**
- Specific URL: **Do NOT** select **Use Regex**.
- Specific URL: Select indicator type: **URL**.
- URLs, domain, and subdomains, case-insensitive, anchored to start: Value: Domain, subdomains and URLs, case insensitive and anchored to the start of the indicator. Example: **(?i)^(https?://)?(([a-zA-Z0-9-]+.)+)?example.com**
- URLs, domain, and subdomains, case-insensitive, anchored to start: Select **Use Regex**.
- URLs, domain, and subdomains, case-insensitive, anchored to start: Select indicator types: **URL**, **Domain**.
- All URLs: Value: URLs with or without a path. Example: **example.com/**
- All URLs: Select **Use Regex**.
- All URLs: Do not select any indicator types.
