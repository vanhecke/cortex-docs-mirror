# SIEM migration

Match a customer Splunk, Sentinel, QRadar or Sigma rule to built-in Cortex
rules. The pack has no detection logic, so every hit is a candidate.

1. Extract the customer rule's behaviour, data source, MITRE technique and
   threshold.
2. Search by technique and data source, then by the behaviour in plain words:
   `bin/cortex-rules search <words> --technique <id> --data <source>`.
3. Read the top cards, including every variation listed on the parent card.
4. Judge each hit as a **likely candidate**, a **possible candidate**, or
   **no match**, with the reason and the differences from the customer rule.
5. For no match, say the customer rule needs a custom correlation rule or BIOC.
6. List what must be confirmed in a tenant before dropping the customer rule:
   data source onboarding, field mapping, threshold, licence module, and a
   look-back that the built-in rule actually fires.
