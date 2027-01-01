# NIST
> Use NIST data with Cortex XSIAM.
Applies to: XSIAM
Other versions: AGENTIX `../../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/nist.md`; AGENTIX `../../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/nist/nist.md`; XSIAM `../nist.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/nist/nist

**Warning:**
**Important**

[shared B0037 B0026]

CVE feed from the NIST National Vulnerability Database (NVD). Use this feed to create a feed of CVEs from NIST, using v2 of the NVD API and supporting the latest CVSS - Common Vulnerability Scoring System standard.

[shared B0024]

*   [FeedNVDv2](https://xsoar.pan.dev/docs/reference/integrations/feed-nv-dv2): This feed pulls CVE information from the NIST National Vulnerability Database using v2.0 of the API.

    By default, CVEs with a REJECTED status are excluded. Enable 'Include Rejected CVEs' to ingest them.

    This integration/feed deprecates the original National Vulnerability Database Feed integraiton as v1.0 of the API is being sunsetted in 2023.

[shared B0025]
