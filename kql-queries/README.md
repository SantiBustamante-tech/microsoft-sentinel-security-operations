# Threat Hunting & Security Log Analysis

I used Microsoft Sentinel and Microsoft Defender Advanced Hunting to explore simulated security telemetry across endpoint, network, identity, and cloud environments.

## Objectives

- Explore security log sources and table schemas.
- Write KQL queries to identify suspicious activity.
- Analyze endpoint alerts using MITRE ATT&CK tactics.
- Investigate firewall traffic and authentication failures.
- Examine AWS API activity and permission failures.
- Build a cross-source security timeline.

## Data Discovery

I explored the available security tables and used KQL aggregation to identify the volume of events across different data sources.

[View query](table-discovery.kql)

![Table Discovery](screenshots/table-discovery.png)

## Endpoint Security — CrowdStrike

I analyzed CrowdStrike alerts by severity, alert type, and MITRE ATT&CK tactic. I also grouped alerts by device to identify endpoints associated with multiple attack tactics.

[Alert Classification](crowdstrike-alerts.kql) | [Device Analysis](crowdstrike-device-analysis.kql)

![CrowdStrike Alerts](screenshots/crowdstrike-alerts.png)

![Device Analysis](screenshots/crowdstrike-device-analysis.png)

## Network Security — Palo Alto Networks

I analyzed firewall activity, blocked connections, source IP addresses, and targeted destination ports to identify potential reconnaissance and suspicious network behavior.

[Firewall Traffic](firewall-traffic.kql) | [Blocked Connections](blocked-connections.kql)

![Blocked Connections](screenshots/blocked-connections.png)

## Identity Security — Okta

I analyzed authentication events and failed login attempts, grouping activity by username, source IP address count, and geographic location.

[Identity Events](okta-events.kql) | [Failed Login Analysis](okta-failed-logins.kql)

![Failed Login Analysis](screenshots/okta-failed-logins.png)

## Cloud Security — AWS CloudTrail

I examined AWS API activity and failed operations to identify potential unauthorized access, permission failures, and suspicious cloud activity.

[AWS Activity](aws-activity.kql) | [Failed Operations](aws-failed-operations.kql)

![AWS Failed Operations](screenshots/aws-failed-operations.png)

## Cross-Source Threat Hunting

I combined security events from CrowdStrike, Palo Alto Networks, Okta, and AWS CloudTrail into a chronological timeline to support multi-source security investigations.

[Cross-Source Timeline Query](cross-source-timeline.kql)

![Cross-Source Timeline](screenshots/cross-source-timeline.png)

## Skills Developed

- Kusto Query Language (KQL)
- SIEM log analysis
- Threat hunting
- Endpoint security analysis
- Network traffic analysis
- Identity security monitoring
- Cloud security monitoring
- MITRE ATT&CK
- Multi-source event analysis

## Lab Reference

This project uses simulated telemetry and exercises from the Microsoft Sentinel Training Lab.

[Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
