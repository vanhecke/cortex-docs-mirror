---
tags:
  - cortex-cloud
---

# Additional References

## Action Statuses

Used by [Get Action Status](../actions#get-public_api-v1-brokers-action_status-{action_id}-) endpoint to describe the possible statuses for a Broker VM action.

| Status          | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| `SUBMITTED`     | Accepted by the tenant; not yet delivered to the broker. |
| `IN_PROGRESS`   | Delivered to the broker, being applied.                  |
| `COMPLETED`     | Successfully applied.                                    |
| `UP_TO_DATE`    | No-op; broker was already in the requested state.        |
| `FAILED`        | Could not be applied; inspect broker status for details. |
| `NOT_AVAILABLE` | Action ID unknown or expired from the actions table.     |

## Broker Applet Configuration Schemas

Used by the Applet Configuration endpoints to list the supported applets and their corresponding configuration schemas.

Used by the [Get Applet Configuration](../applets#get-public_api-v1-brokers-{device_id}-applets-{applet_name}-) endpoint to list the supported applets and their corresponding configuration schemas.

| `applet_name`          | Purpose                                | Request schema             | GET response schema                   |
| ---------------------- | -------------------------------------- | -------------------------- | ------------------------------------- |
| `syslog`               | Syslog ingestion (UDP/TCP/secure\_TCP) | `SyslogConfig`             | `SyslogGetConfigResponse`             |
| `kafka`                | Kafka topic ingestion                  | `KafkaConfig`              | `KafkaGetConfigResponse`              |
| `db`                   | Database query ingestion               | `DbCollectorConfig`        | `DbCollectorGetConfigResponse`        |
| `ftp`                  | FTP / SFTP / FTPS file collection      | `FtpConfig`                | `FtpGetConfigResponse`                |
| `file`                 | Generic shared-folder log collection   | `FileConfig`               | `FileGetConfigResponse`               |
| `csv`                  | CSV-specific shared-folder collection  | `CsvConfig`                | `CsvGetConfigResponse`                |
| `wec`                  | Windows Event Collector                | `WecConfig`                | `WecGetConfigResponse`                |
| `netflow`              | Netflow data sources (UDP per-port)    | `NetflowConfig`            | `NetflowGetConfigResponse`            |
| `network_mapper`       | Network mapping / port scanning        | `NetworkMapperConfig`      | `NetworkMapperGetConfigResponse`      |
| `local_agent_settings` | Local agent proxy + content caching    | `LocalAgentSettingsConfig` | `LocalAgentSettingsGetConfigResponse` |

## Broker Log Bundle Status Codes

Used by the [Get Log Bundle Status](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/broker-vm-tenant-side/logs#get-public_api-v1-brokers-{device_id}-logs-status-) endpoint to explain the status codes returned when requesting a log bundle from a Broker VM.

| `code`                          | Meaning                                                                                                                    |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `LogRequestInProgress`          | Request submitted or pulled by the broker; not yet completed.                                                              |
| `LogRequestSucceeded`           | Bundle ready for download.                                                                                                 |
| `LogRequestTimedout`            | Broker did not produce the bundle in time.                                                                                 |
| `LogBundleCollectionInVMFailed` | The broker reported a failure during collection, or no usable request row exists (error / never requested / already GC'd). |
