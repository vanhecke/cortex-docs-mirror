---
description: Understand CVEs inferred from externally discovered service versions.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Externally inferred CVEs

Cortex Cloud identifies externally inferred CVEs by comparing the product name and version of an active service, if identifiable, with CVEs for those products in the National Vulnerability Database (NVD). We categorize externally inferred CVE matches as high or medium confidence based on the version information that is available on the service and from NVD.

* **High Confidence Match**—Precise version information is available both from the service and from NVD. Cortex Cloud generates issues for high-confidence externally inferred CVEs.
* **Medium Confidence Match**—Part of the version information from the service matches the NVD entry for the CVE, but the version information from the service or from NVD has additional characters. Cortex Cloud creates findings for medium-confidence externally inferred CVEs but will not generate issues.

{% hint style="info" %}
### Note

An externally inferred CVE might impact your service or asset, but additional investigation is required to confirm that the CVE is actually present.
{% endhint %}

<details>

<summary>Examples of externally inferred CVE matches</summary>

<table data-header-hidden><thead><tr><th></th><th></th><th width="128.5"></th><th></th></tr></thead><tbody><tr><td>Service information available from ASM scan</td><td>CVE information available from NVD</td><td>Match result</td><td>Details</td></tr><tr><td>Apache v 2.4.49</td><td>CVE-2021-41773Affects cpe:2.3<span data-gb-custom-inline data-tag="emoji" data-code="1f170">🅰️</span>apache:http_server:2.4.49:*:*:*:*:*:*:*</td><td>High Confidence Match</td><td>Because the CPE information from NVD matches the version of Apache indicated from the scan, this is a high confidence match.</td></tr><tr><td>Apache v 2.4.49c</td><td>CVE-2021-41773Affects cpe:2.3<span data-gb-custom-inline data-tag="emoji" data-code="1f170">🅰️</span>apache:http_server:2.4.49:*:*:*:*:*:*:*</td><td>Medium Confidence Match</td><td>Because the version numbers from the service and the NVD information match, except for the additional character in the version from the service, this is a medium confidence match.</td></tr><tr><td>Apache v 2.4.50</td><td>CVE-2021-41773Affects cpe:2.3<span data-gb-custom-inline data-tag="emoji" data-code="1f170">🅰️</span>apache:http_server:2.4.49:*:*:*:*:*:*:*</td><td>No Match</td><td>Because the CPE information from NVD indicates a version of Apache that is different than the one we saw in the scan, this does not match.</td></tr><tr><td>Apache v 2.4.50 (Running on Red Hat Enterprise Linux 6 (RHEL6), which is not affected by this CVE)</td><td>CVE-2022-22719Affects cpe:2.3<span data-gb-custom-inline data-tag="emoji" data-code="1f170">🅰️</span>apache:http_server:*:*:*:*:*:*:*:* (up to and including 2.4.52)</td><td>High Confidence Match</td><td>Because the CPE information from NVD matches the version of apache indicated from the scan, this is a high confidence match. Cortex Cloud cannot determine if mitigating controls are in place or the underlying OS, so this pairing will still generate a high confidence match.</td></tr><tr><td>Apache (any version number)</td><td>CVE-2012-3526Affects cpe:2.3<span data-gb-custom-inline data-tag="emoji" data-code="1f170">🅰️</span>apache:http_server:*:*:*:*:*:*:*:*</td><td>No match</td><td>Because this CVE does not indicate any specific version number, we do not consider it a match for any version of Apache http_server, regardless of version information.</td></tr></tbody></table>

</details>
