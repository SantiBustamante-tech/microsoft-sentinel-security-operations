# Multi-Tactic Endpoint Compromise Detection

## Objective

Detect potentially compromised endpoints by identifying devices associated with multiple MITRE ATT&CK tactics within a short time window.

## Detection Configuration

| Component | Configuration |
|---|---|
| Platform | Microsoft Sentinel / Microsoft Defender |
| Data source | CrowdStrikeAlerts |
| Severity | High |
| Detection threshold | 3 or more distinct MITRE ATT&CK tactics |
| Lookback period | 4 hours |
| Execution frequency | 1 hour |
| Impacted entity | Device |

## Detection Logic

The detection filters high and critical severity CrowdStrike alerts, groups events by endpoint, and calculates the number of distinct MITRE ATT&CK tactics associated with each device.

Endpoints that meet the detection threshold are flagged for further investigation.

[View KQL Detection Query](detection-query.kql)

## Detection Query Results

![Detection Results](detection-results.png)

## Rule Configuration

![Rule Configuration](rule-configuration.png)

## Custom Detection Rule

![Created Detection Rule](rule-created.png)

## Validation

Alert generation and detection effectiveness are being verified using simulated training telemetry.

## Skills Developed

- KQL detection logic
- Custom detection rules
- MITRE ATT&CK
- Endpoint security monitoring
- Alert aggregation
- Threshold-based detection
- Security alert validation

## Reference

Detection logic is based on Exercise 1 of the Microsoft Sentinel Training Lab and was implemented in my Azure lab environment.
