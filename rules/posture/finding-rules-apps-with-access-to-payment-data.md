# Apps with Access to Payment Data

ID: posture/finding-rules-apps-with-access-to-payment-data
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

It falls under high-risk scope because it touches sensitive cardholder and transaction information. allow only business-critical apps to retain payment data access. Recommended Value: Should be equal to [ No apps with the 'read payment data' scope. ]

## Response

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Apps & sales channels'. Click on 'Develop apps' Click on Created app and navigate to configuration Check Payment Scope for app as per recommandation
