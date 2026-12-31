# Mercado Pago Access Token detected in code
RuleID: APPSEC_SECRET_375
Sev: CRITICAL
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-375

## Impact

Mercado Pago Access Tokens provide access to payment processing and financial data. Exposed tokens could allow attackers to process unauthorized transactions, access customer payment information, or manipulate payment flows. This could result in financial loss and regulatory violations. Revoke immediately and notify affected parties.

## How to Fix

Revoke the Mercado Pago Access Token immediately. Review all transactions for unauthorized activity. Generate a new token and implement proper secret management practices.
