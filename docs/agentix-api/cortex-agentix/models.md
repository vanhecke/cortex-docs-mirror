# Models

Path: Cortex AgentiX APIs > Cortex Agentix > Models
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/models
API version: Cortex AgentiX
## The reply object

```yaml
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```


## Parts

- [Part 2](models--02-the-createissue-object.md)
- [Part 3](models--03-the-issue-object.md)
