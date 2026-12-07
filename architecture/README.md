# Lab Architecture

I set up a Microsoft Sentinel environment in Azure to practice security monitoring, threat hunting, incident investigation, detection engineering, and automated response.

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

## Environment

| Component | Configuration |
|---|---|
| Cloud platform | Microsoft Azure |
| Subscription | Pay-As-You-Go |
| Resource group | Project-Admin |
| Region | East US |
| Log Analytics workspace | projectsoc |
| SIEM | Microsoft Sentinel |
| Security portal | Microsoft Defender |
| Identity management | Microsoft Entra ID |
| Automation | Azure Automation and Logic Apps |

## Environment Setup

- Configured a Log Analytics workspace and Microsoft Sentinel.
- Connected the workspace to the Microsoft Defender portal.
- Configured Azure RBAC permissions and a user-assigned managed identity.
- Deployed the Microsoft Sentinel training lab.
- Configured Automation Accounts for telemetry ingestion and custom detection rules.

## Data Sources

The lab uses simulated security telemetry from multiple platforms, including:

- CrowdStrike
- Palo Alto Networks
- Okta
- AWS
- Microsoft threat intelligence
- 
## Azure Resources

![Resource Group](resource-group.png)

## Log Analytics Workspace

![Workspace](sentinel-workspace.png)

## Microsoft Defender Integration

![Defender Integration](defender-integration.png)

## Automation Accounts

![Automation Accounts](automation-accounts.png)

## Data Flow

Security logs are ingested into the Log Analytics workspace, where Microsoft Sentinel can analyze the data using KQL queries and detection rules. Alerts and incidents can then be investigated through the Microsoft Defender portal.

## Lab Reference

[Microsoft Sentinel Training Lab](https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Microsoft-Sentinel-Training-Lab)
