# Troubleshooting

## Issue 1: Missing Azure Resource Providers

During the initial deployment, I ran into errors with the playbooks, detection rules, and event ingestion.

After reviewing the deployment logs, I found that two resource providers were not registered:

- Microsoft.Automation
- Microsoft.Web

![Deployment failure](deployment-failed.png)

I registered both providers at the subscription level and redeployed the template.

**Outcome:** The missing resource provider errors were resolved.

## Issue 2: Automation Account Limit

During the second deployment, I received an error stating that my subscription only allowed one Automation Account per region.

![Deployment failure2](deployment-failed2.png)

The training lab requires two Automation Accounts, one for detection rules and another for data ingestion.

I upgraded my Azure subscription to Pay-As-You-Go and redeployed the template.

**Outcome:** Both Automation Accounts were created successfully, and the training telemetry ingestion runbook started running.

![Successful deployment](deployment-success.png)
