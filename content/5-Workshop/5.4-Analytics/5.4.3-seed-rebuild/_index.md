---
title : "Seed Region/Rule Configuration and Run Controlled Rebuild"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

#### Objective

Seed the 5 regions and approved Robusta cultivation rules into `Configuration`, run `invoke_rebuild.py` to generate initial `BRIEFING#LATEST` records, verify results in DynamoDB and CloudWatch Logs, and store the table names for TV3 and TV4.

#### 1. Seed Regions and Rules into `Configuration`

Run `seed_config_int.py` inside `analytics/`:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
.\.venv\Scripts\python.exe scripts/seed_config_int.py --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse
```

**Expected result:** Terminal prints `Seeded 11 config items into agripulse-int-tv2-Configuration`. Open [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → `agripulse-int-tv2-Configuration` → click **Run** to view all **11 items** (`REGIONS` / `REGION#<id>`, `RULESET#active`, and `RULE#*`).

![Seed Config INT Items](/images/5-Workshop/5.4-Analytics/seed-config-int.png)

{{% notice note %}}
Only rules with `reviewStatus = "APPROVED"` are evaluated by `AnalysisEngine` for public briefings and email alerts. Subsequent writes to `Configuration` automatically trigger `ConfigurationStreamMapping` to recompute impacted regions.
{{% /notice %}}

#### 2. Run a Controlled Rebuild (`job: "rebuild"`)

Execute `invoke_rebuild.py` to compute `BRIEFING#LATEST` for all 5 stations (`suppress_price_events=True` prevents sending historical price notifications during bootstrap):

```powershell
.\.venv\Scripts\python.exe scripts/invoke_rebuild.py --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse
```

**Expected result:** Returns JSON containing all 5 regions with `outcome: "WRITTEN"` (or `"UNCHANGED"`) and `status: "FRESH"`. Open [CloudWatch Logs](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logsV2:log-groups) → `/aws/lambda/agripulse-int-tv2-AnalysisEngine` → latest log stream to inspect the `"step": "region_analysis"` JSON log event.

![AnalysisEngine Region Analysis Log](/images/5-Workshop/5.4-Analytics/invoke-rebuild-output.png)

#### 3. Inspect `BRIEFING#LATEST` in `RegionalInsights` (Console & CLI)

1. Open [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → `agripulse-int-tv2-RegionalInsights` → expand **Filters**, set **Attribute name** = `SK`, **Condition** = `Equal to`, **Value** = `BRIEFING#LATEST` → click **Run**.
**Expected result:** Returns **5 items** corresponding to `REGION#dl-bmt`, `REGION#dl-bh`, `REGION#dn-gn`, `REGION#ld-dl`, and `REGION#gl-pl`.

![RegionalInsights BRIEFING#LATEST Items](/images/5-Workshop/5.4-Analytics/regional-insights-items.png)

2. Save both output table names and inspect the full JSON of `dl-bmt` via `key.json` (avoids PowerShell 5.1 inline JSON quoting issues):

```powershell
$ConfigTable   = Get-StackOutput agripulse-int-analytics ConfigurationTableName
$InsightsTable = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName

'{"PK":{"S":"REGION#dl-bmt"},"SK":{"S":"BRIEFING#LATEST"}}' | Out-File -Encoding ascii key.json
aws dynamodb get-item --table-name $InsightsTable --key file://key.json --region ap-southeast-1 --profile agripulse
```

**Expected result:** Outputs the complete DynamoDB JSON attributes (`weatherRegionId`, `waterBalance`, `weatherWindows`, `verification`, `price`, `advice`, `status`) matching the structure shown in Step 5.4.1.
