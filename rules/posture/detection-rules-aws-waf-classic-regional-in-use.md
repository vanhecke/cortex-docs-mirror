# AWS WAF Classic (Regional) in use

ID: posture/detection-rules-aws-waf-classic-regional-in-use
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Classic WAF usage indicates a potential security misconfiguration. Using outdated AWS WAF Classic instead of the more robust WAFv2 exposes applications to increased risk of application-layer attacks. AWS WAF Classic offers limited protection compared to WAFv2. Its restricted rule set and capabilities make it less effective against sophisticated attacks. Attackers could exploit this limitation to bypass security controls, leading to data breaches, unauthorized access, or service disruption. Failure to upgrade increases the attack surface and compromises overall security posture. The impact of this misconfiguration includes inadequate protection against modern web attacks, resulting in potential data breaches, application compromise, and reputational damage. Migrating to WAFv2 provides enhanced protection with advanced features like managed rules, improved performance, and more granular control over traffic filtering. To mitigate this, immediately decommission AWS WAF Classic instances. Migrate to AWS WAFv2, configuring robust web ACLs with appropriate rules and managed rulesets. Regularly review and update WAFv2 rules to adapt to evolving threats and ensure optimal security.

## Response

Manual steps: AWS WAF Classic Web Acl Resource - Manual remediation steps: To migrate a web ACL from AWS WAF Classic to AWS WAF, follow below URL: https://docs.aws.amazon.com/waf/latest/developerguide/waf-migrating-procedure.html
