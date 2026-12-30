# Detection readiness and learning period

Path: Cortex XDR Documentation > Insights & tips - Cortex XDR > Detection engineering and threat intelligence > Detection readiness and learning period
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/detection-readiness-and-learning-period
Products: cortex-xdr
Summary: Learn when Cortex XDR detections activate and how analytics learning periods establish baselines.
Detections in Cortex XDR start at different times depending on the type of detection.

| Detection type | When it starts |
| --- | --- |
| Agent prevention (malware, exploits, ransomware) | As soon as the agent installs and receives its policy |
| IOC, BIOC, and correlation rules | As soon as relevant data is ingested |
| Analytics (behavioral) detectors | After each detector's activation and training periods |

### Analytics learning periods

Analytics detectors need data to build a baseline before they can flag anomalies. Each detector has:

* An **activation period**, to gather enough data before it starts running.
* A **training period**, used to build and continuously tune the baseline.
* A **test period**, used to compare recent activity against the baseline.

The periods are detector-specific, and they start when relevant data begins to arrive, not when the full deployment is complete. Onboard high-value sources early so their baselines are ready sooner. See [Analytics detection time intervals](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/threat-management/analytics/analytics-detection-time-intervals) and the [Analytics alerts reference](https://cortex-docs.paloaltonetworks.com/analytics-alerts/cortex-analytics-alert-reference) for the requirements of each detector.
