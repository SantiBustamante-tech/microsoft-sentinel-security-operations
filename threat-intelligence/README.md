# Threat Intelligence & IOC Analysis

## Overview

I integrated Microsoft Defender Threat Intelligence (MDTI) with Microsoft Sentinel to explore threat intelligence indicators and correlate indicators of compromise (IOCs) against simulated network and cloud security telemetry.

## Objectives

- Configure a threat intelligence data connector.
- Explore STIX-formatted threat intelligence indicators.
- Analyze indicator types, confidence scores, and validity periods.
- Correlate threat intelligence with firewall and cloud activity using KQL.
- Review threat intelligence coverage and indicator lifecycle management.

## Threat Intelligence Solution

I installed the Threat Intelligence solution through the Microsoft Sentinel Content Hub.

![Threat Intelligence Solution](screenshots/threat-intelligence-solution.png)

## MDTI Data Connector

I configured the Microsoft Defender Threat Intelligence data connector to ingest indicators into the ThreatIntelIndicators table.

![MDTI Connector](screenshots/mdti-connector.png)

## Indicator Discovery

I used KQL to explore available threat intelligence records, including IP addresses, domains, URLs, and file hashes.

[Indicator Discovery Query](queries/indicator-discovery.kql) | [Recent Indicators Query](queries/recent-indicators.kql)

![Indicator Discovery](screenshots/indicator-discovery.png)

## Indicator Investigation

I reviewed individual threat indicators to understand their observable values, confidence scores, validity periods, and available threat context.

![Indicator Details](screenshots/indicator-details.png)

## IOC Correlation

I used KQL inner joins to correlate active IPv4 threat intelligence indicators with Palo Alto firewall logs and AWS CloudTrail activity.

The queries were designed to identify potential communication with known malicious infrastructure.

[Firewall IOC Matching](queries/firewall-ioc-matching.kql) | [AWS IOC Matching](queries/aws-ioc-matching.kql)

![Firewall IOC Matching](screenshots/firewall-ioc-matching.png)

## Threat Intelligence Coverage

I analyzed active indicator records by observable type, average confidence score, and age distribution.

[Indicator Confidence](queries/indicator-confidence.kql) | [Indicator Age](queries/indicator-age.kql)

![Indicator Confidence](screenshots/indicator-confidence.png)

## Lab Limitations

The training environment uses simulated security telemetry. IOC correlation queries may return no matches because the synthetic telemetry does not necessarily contain indicators from Microsoft's real-world threat intelligence feed.

## Skills Developed

- Threat Intelligence Analysis
- Indicator of Compromise (IOC) Analysis
- Microsoft Defender Threat Intelligence
- KQL Joins and Data Correlation
- STIX Fundamentals
- Threat Intelligence Data Connectors
- Network and Cloud Security Monitoring
- Indicator Confidence and Lifecycle Analysis

## Reference

This exercise is based on the Microsoft Sentinel Training Lab.

[Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
