# Models

Path: Cortex Cloud APIs > Unified Rules > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/unified-rules/models
API version: Cortex Cloud
## The Severity object

```yaml
components:
  schemas:
    Severity:
      description: |-
        The priority level assigned to findings detected by the rule.
        - `CRITICAL` — Highest priority. Requires immediate attention.
        - `HIGH` — High priority. Should be addressed promptly.
        - `MEDIUM` — Medium priority. Should be addressed in the near term.
        - `LOW` — Low priority. Address when resources allow.
        - `INFO` — Informational only. No immediate action required.
      enum:
      - CRITICAL
      - HIGH
      - MEDIUM
      - LOW
      - INFO
      type: string
```


## Parts

- [Part 2](models--02-the-cloudprovider-object.md)
- [Part 3](models--03-the-cspmrule-object.md)
- [Part 4](models--04-the-publicunifiedruleresponse-object.md)
- [Part 5](models--05-the-publicunifiedrulelistresponse-object.md)
- [Part 6](models--06-the-moduleresult-publicdetectionrule-object.md)
- [Part 7](models--07-the-publicunifiedrulemultistatusresponse-object.md)
- [Part 8](models--08-the-createcspmruleparams-object.md)
- [Part 9](models--09-the-createunifiedrulerequest-object.md)
- [Part 10](models--10-the-updateunifiedrulerequest-object.md)
