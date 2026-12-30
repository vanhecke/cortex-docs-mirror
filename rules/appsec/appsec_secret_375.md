# Mercado Pago Access Token detected in code

ID: appsec/appsec_secret_375
Severity: Critical
Tags: cortex-cloud, appsec

Mercado Pago Access Tokens provide access to payment processing and financial data. Exposed tokens could allow attackers to process unauthorized transactions, access customer payment information, or manipulate payment flows. This could result in financial loss and regulatory violations. Revoke immediately and notify affected parties.

## Response

Revoke the Mercado Pago Access Token immediately. Review all transactions for unauthorized activity. Generate a new token and implement proper secret management practices.
