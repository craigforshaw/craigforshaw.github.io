+++
title = 'A Baseline for Defender for Cloud and Microsoft Sentinel: Protecting the Azure Assets Attackers Want'
date = '2026-12-09T09:00:00+00:00'
draft = false
slug = 'defender-for-cloud-sentinel-monitoring-baseline'
tags = ['Microsoft Security', 'Defender for Cloud', 'Microsoft Sentinel', 'Azure', 'Key Vault', 'Threat Detection']
description = 'A light, practical starter baseline: which Azure resources to mark as critical in Defender for Cloud, which plans to enable, and what to monitor and tune in Microsoft Sentinel.'

[cover]
image = 'cover.png'
alt = 'Published CVE records: 28,961 in 2023, 40,077 in 2024 and 48,244 in 2025. The line ends at 115,208 for 2026 through 9 December at 12:00 UTC, not a full-year total.'
relative = true
+++

The [CVE Program](https://www.cve.org/About/Metrics) recorded 48,244 published CVEs in all of 2025. By noon UTC on 9 December 2026, the [CVE List snapshot](https://github.com/CVEProject/cvelistV5/releases/tag/cve_2026-12-09_1200Z) already contained **115,208 records published in 2026**. That last point on the chart is a year-to-date count by publication date, excluding rejected records.

Those are disclosures, not attack counts. For an Azure team, the useful question is which of those vulnerabilities could give someone a route to **your identities, secrets, data or the endpoints that protect them**. That route often starts with a CVE in an internet-facing app: the attacker gets code running on the workload, takes its managed identity token or app secrets, and uses them for **lateral movement** towards Key Vault, storage and eventually the control plane.

```mermaid {caption="How one app CVE becomes an Azure incident."}
flowchart LR
    CVE["Unpatched CVE in an<br/>internet-facing app"]
    EXEC["Code running<br/>on the workload"]
    CRED["Managed identity token,<br/>app secrets, network access"]
    KV["Key Vault<br/>secrets and keys"]
    ST["Storage<br/>data and backups"]
    CP["More identities<br/>and the control plane"]
    CVE --> EXEC --> CRED
    CRED --> KV
    CRED --> ST
    KV --> CP
    click CRED "https://learn.microsoft.com/azure/defender-for-cloud/how-to-manage-attack-path" "Attack path analysis"
```

Defender CSPM's [attack path analysis](https://learn.microsoft.com/azure/defender-for-cloud/how-to-manage-attack-path) maps exactly these routes, from an exposed entry point to a critical target. The good news is you don't need a huge programme to get decent coverage. You need to tell your tools what matters, switch on the right detections and make sure the loud signals reach a human.

This post is a starter baseline. It is deliberately light, so treat it as a day-one checklist rather than a complete detection strategy.

## How the pieces fit together

Defender for Cloud generates the alerts, Defender XDR correlates them into incidents, and Sentinel adds your own detections and automation on top. **Critical asset tagging** is what lets the whole chain prioritise the right resources.

```mermaid {caption="Signal flow from Azure to the SOC. Dotted lines are the extra context you add."}
flowchart LR
    AZ["Azure estate<br/>Key Vault, Storage,<br/>Servers, Control plane"]
    DFC["Defender for Cloud<br/>plans and CSPM"]
    XDR["Defender XDR<br/>incidents"]
    SEN["Microsoft Sentinel<br/>analytics and automation"]
    SOC(["SOC triage"])
    CA{{"Critical asset<br/>criticality"}}
    AZ --> DFC --> XDR <--> SEN --> SOC
    AZ -. "diagnostic logs" .-> SEN
    CA -.-> DFC
    CA -.-> XDR
    click CA "https://learn.microsoft.com/security-exposure-management/critical-asset-management" "Critical asset management"
    click SEN "https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal" "Sentinel in the Defender portal"
```

One heads-up before we start: Microsoft is moving Sentinel into the Defender portal, and the Azure portal experience is not supported after **31 March 2027**. If you haven't onboarded yet, plan it now. Everything below works the same way, you just click in a different place.

## Step 1: Mark your critical assets

Critical asset management lives in **Microsoft Security Exposure Management**. You can reach it from Defender for Cloud via *Environment settings → Resource criticality → Open Defender portal*, or directly in the Defender portal under *Exposure management → Critical assets*.

You need **Defender CSPM** enabled and the Security Operator role (or higher) to create rules. Each asset gets a criticality of *Very High, High, Medium or Low*, using the predefined classifications or your own rules built with the query builder. If several rules match, the highest one wins, and it can take up to two hours for tags to appear.

Once tagged, critical assets get a crown indicator, show up in **attack paths** that lead to them, and have their recommendations prioritised. That is the whole point: when everything is "high", nothing is.

A starter list to tag:

| Asset | Why attackers want it | Suggested criticality |
|---|---|---|
| Key Vaults holding production secrets, keys and certificates | One vault can unlock many systems | {{< criticality "Very High" >}} |
| Storage accounts with sensitive data, backups or Terraform state | Data theft, ransomware and tampering | {{< criticality "Very High" >}} |
| Servers hosting identity infrastructure (domain controllers, Entra Connect) | Compromise here is tenant-wide | {{< criticality "Very High" >}} |
| Internet-facing VMs, App Services and APIs | The usual initial access route for new CVEs | {{< criticality "High" >}} |
| Production databases with sensitive data | Direct data theft | {{< criticality "High" >}} |
| Log Analytics and Sentinel workspaces | Attackers love deleting the evidence | {{< criticality "High" >}} |
| CI/CD service connections and service principals | Quiet route to production | {{< criticality "High" >}} |
| AKS clusters and container registries | Supply chain and lateral movement | {{< criticality "Medium" >}} or {{< criticality "High" >}} |

Use **Medium** for lower-impact clusters and registries; choose **High** when they support critical production services.

## Step 2: Turn on the Defender plans that match

Now make sure the workload protection plans line up with that list. You don't have to enable everything everywhere on day one, but the plans below cover the high-value targets.

| Target | Defender plan | What you get |
|---|---|---|
| Everything | **Defender CSPM** | Attack paths, critical asset context and prioritised recommendations |
| Key Vaults | **Defender for Key Vault** | Alerts on suspicious access, Tor usage, unusual volume and unusual secret listing |
| Storage | **Defender for Storage** | Malware scanning, sensitive data threat detection, activity monitoring and SAS misuse detection |
| Servers (endpoints) | **Defender for Servers P2** | Defender for Endpoint integration and agentless scanning for vulnerabilities, secrets and malware |
| Control plane | **Defender for Resource Manager** | Detects suspicious management operations, recon and known attack toolkits |
| Web apps, databases, containers, APIs | The matching plans | Workload specific alerts |

Defender for Storage works without any extra logging. Diagnostic logs only matter when you want to write your own Sentinel rules, which we'll get to in a minute.

### What an attack on your assets looks like

It helps to map the detections to the stages of an attack. If you have coverage at each stage, an attacker has to avoid a lot of tripwires.

```mermaid {caption="A typical attack chain against Azure, and where the detections fire."}
flowchart LR
    subgraph S1["1. Initial access"]
        direction TB
        A1["Phished credentials, exposed app<br/>or unpatched CVE"]
        D1["Defender for Servers<br/>App Service and Resource Manager alerts"]
    end
    subgraph S2["2. Credential access"]
        direction TB
        A2["Secrets pulled from Key Vault"]
        D2["Defender for Key Vault alerts<br/>Mass retrieval and 403 spikes"]
    end
    subgraph S3["3. Collection and exfiltration"]
        direction TB
        A3["Bulk reads from Storage"]
        D3["Defender for Storage alerts<br/>Bulk read and SAS queries"]
    end
    subgraph S4["4. Impact and evasion"]
        direction TB
        A4["Delete backups,<br/>disable logs and plans"]
        D4["Activity log rules<br/>Resource Manager alerts"]
    end
    A1 --> D1
    A2 --> D2
    A3 --> D3
    A4 --> D4
    S1 --> S2 --> S3 --> S4
```

## Step 3: Tune Defender for Cloud alerts (carefully)

Defender for Cloud alerts come in four severities: {{< severity "High" >}}, {{< severity "Medium" >}}, {{< severity "Low" >}} and Informational. A sensible baseline for the critical assets above is:

- {{< severity "High" >}} and {{< severity "Medium" >}} alerts create an incident and page someone.
- {{< severity "Low" >}} alerts create an incident only when the resource is a critical asset.
- **Informational** alerts are for hunting and context.

Make sure email notifications for High severity alerts go to a mailbox the SOC actually reads, rather than only the subscription owner.

When an alert is noisy and benign, use a **suppression rule** instead of ignoring it:

- Scope it to the **alert type and the specific entity** (for example one scanner's IP), not the whole subscription.
- Always set an **expiry** so the rule can't live forever.
- Use **Simulate** first to see what would have been dismissed.
- Remember that a rule only applies to alert types that have already fired at least once.

One important caution from the Key Vault docs: **don't dismiss an alert just because you recognise the user or app**. A compromised identity that you recognise is exactly what an attacker looks like.

## Step 4: A baseline for Sentinel

Defender for Cloud alerts are only half of the story, because they won't tell you when someone changes the settings that protect you. Sentinel fills that gap using your own logs.

### Connect the data

| Data | Table | Why |
|---|---|---|
| Defender for Cloud alerts | `SecurityAlert` and Defender XDR incidents | Your starting point, already correlated |
| Azure Activity | `AzureActivity` | Control plane changes such as plan downgrades and key listing |
| Entra sign-ins and audit | `SigninLogs`, `AuditLogs` | Who is behind the access |
| Key Vault audit | `AZKVAuditLogs` | Secret reads, denied access, purges |
| Blob storage | `StorageBlobLogs` | Bulk reads, anonymous access, deletions |

Once Sentinel is in the Defender portal, Defender for Cloud alerts already flow through Defender XDR, but still install the **Defender for Cloud solution** from the Content Hub for the built-in content. If you are still on the Azure portal, use the tenant-based Defender for Cloud connector rather than the legacy subscription-based one.

Key Vault and Storage logs are **not on by default**. Create diagnostic settings that send them to your workspace (the `AuditEvent` category for Key Vault, and read, write and delete for Blob). Deploy them with **Azure Policy** so new resources are covered automatically. To keep costs sensible, start with the critical assets and use a data collection rule transformation to drop fields you don't need.

### Switch on the built-in rules

From the Content Hub, install the **Azure Key Vault**, **Azure Activity** and **Microsoft Defender for Cloud** solutions. The Key Vault ones are a good start: *Sensitive Azure Key Vault operations* (deletes, purges and backups) and *Mass secret retrieval from Azure Key Vault*.

Be aware that these template rules default to {{< severity "Low" >}} severity. Raise them to {{< severity "Medium" >}} or {{< severity "High" >}} when they target a critical asset.

### Add a few of your own

These are starting points. Test them in your workspace and adjust the thresholds to your normal baseline.

**Someone changed the protections or the keys to the kingdom** (control plane):

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| where ActivityStatusValue in~ ("Success", "Succeeded")
| where OperationNameValue in~ (
    "Microsoft.Security/pricings/write",
    "Microsoft.Insights/diagnosticSettings/delete",
    "Microsoft.KeyVault/vaults/write",
    "Microsoft.KeyVault/vaults/delete",
    "Microsoft.Storage/storageAccounts/listKeys/action",
    "Microsoft.Storage/storageAccounts/write",
    "Microsoft.Authorization/roleAssignments/write")
| project TimeGenerated, Caller, CallerIpAddress,
          OperationNameValue, ResourceGroup, ResourceId
```

**Probing Key Vaults** (a spike of denied requests from one source):

```kusto
AZKVAuditLogs
| where TimeGenerated > ago(1h)
| where HttpStatusCode == 403
| summarize Denied = count(),
            Vaults = dcount(_ResourceId),
            Operations = make_set(OperationName, 10)
            by CallerIpAddress
| where Denied > 20 or Vaults > 3
```

A normal Key Vault authentication handshake shows up as a `401`, which is why this one filters on `403`.

**Bulk reads from Storage** (possible exfiltration):

```kusto
StorageBlobLogs
| where TimeGenerated > ago(1h)
| where OperationName in ("GetBlob", "ListBlobs", "GetBlobProperties")
| where StatusText == "Success"
| extend CallerIp = tostring(split(CallerIpAddress, ":")[0])
| summarize Reads = count(),
            Blobs = dcount(Uri),
            GB = round(sum(ResponseBodySize) / 1073741824.0, 2)
            by AccountName, CallerIp, AuthenticationType
| where Blobs > 1000 or GB > 5 or AuthenticationType == "Anonymous"
```

Run this one against your critical accounts only, because public static websites will generate a lot of anonymous reads. The port split assumes IPv4 callers.

### Let the watchlist do the prioritising

Keep a small `CriticalAssets` **watchlist** of resource IDs and use it to scope rules or to raise incident severity with an automation rule:

```kusto
let Critical = toscalar(
    _GetWatchlist('CriticalAssets')
    | summarize make_list(tolower(tostring(SearchKey))));
AzureActivity
| where tolower(ResourceId) has_any (Critical)
```

### Check your coverage with SOC optimization

Sentinel's **SOC optimization** looks at the data you ingest against the threats you care about and tells you where the gaps are. Coverage is rated High when more than 75% of the recommended rules are active, Medium at 30 to 74% and Low below that. It is a handy scorecard to revisit every month.

## Step 5: Put it all together in a triage flow

Tagging and tuning only pay off if the people on the other end know what to do first. Here is a simple model to start with. Click the boxes for the docs.

```mermaid {caption="A starter triage model. Adjust the priorities to match your own SLAs."}
flowchart TD
    A(["New alert or incident"]) --> B{"Critical asset?"}
    B -- Yes --> C{"Severity Medium<br/>or higher?"}
    C -- Yes --> P1["P1: investigate now"]
    C -- No --> P2["P2: review the same day"]
    B -- No --> D{"Severity High?"}
    D -- Yes --> P2
    D -- No --> E{"Known benign<br/>and repeatable?"}
    E -- Yes --> T["Tune with a scoped,<br/>expiring suppression rule"]
    E -- No --> P3["P3: weekly review queue"]
    click B "https://learn.microsoft.com/security-exposure-management/critical-asset-management" "Critical asset management"
    click T "https://learn.microsoft.com/azure/defender-for-cloud/alerts-suppression-rules" "Suppress alerts from Defender for Cloud"
    style P1 fill:#c0392b,color:#fff,stroke:#7b241c
    style P2 fill:#d68910,color:#fff,stroke:#9c640c
    style P3 fill:#2e86c1,color:#fff,stroke:#1b4f72
```

## Your starter checklist

These boxes are interactive and your progress is saved in this browser, so feel free to tick them off as you go.

**Day 1**

- [ ] Enable Defender CSPM on your production subscriptions
- [ ] Enable the Key Vault, Storage, Resource Manager and Servers plans
- [ ] Tag your Key Vaults, sensitive storage and identity servers as Very High
- [ ] Send High severity alert emails to a shared SOC mailbox
- [ ] Confirm Defender for Cloud alerts appear in Sentinel and Defender XDR

**Week 1**

- [ ] Create diagnostic settings for critical Key Vaults and storage accounts
- [ ] Install the Defender for Cloud, Azure Key Vault and Azure Activity solutions
- [ ] Enable the built-in rules and raise their severity for critical assets
- [ ] Add the three KQL rules above, tuned to your environment
- [ ] Create the `CriticalAssets` watchlist

**Month 1**

- [ ] Generate sample alerts in Defender for Cloud and check they reach your SOC queue
- [ ] Review noisy alerts and add scoped, expiring suppression rules (use Simulate)
- [ ] Roll the diagnostic settings out with Azure Policy
- [ ] Review the SOC optimization recommendations
- [ ] Plan or complete your move to the Defender portal before 31 March 2027

## Summary

You can't stop CVEs from being published, but you can control how quickly you notice the things that matter being touched. The recipe is simple:

1. **Tag the crown jewels** so every tool knows what matters.
2. **Enable the plans** that watch those assets.
3. **Tune carefully** with scoped, expiring rules.
4. **Add Sentinel detections** for the changes Defender can't see.
5. **Agree a triage flow** so critical alerts get a human quickly.

Start with the checklist and then iterate. A small baseline that you actually review beats a perfect one that nobody opens.

{{< small >}}**AI disclosure:** This post was written with the assistance of AI and reviewed and edited by Craig Forshaw. Check the technical guidance against current Microsoft documentation and your own environment.{{< /small >}}

### Useful links

- [Critical asset management](https://learn.microsoft.com/security-exposure-management/critical-asset-management)
- [Defender for Key Vault](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-key-vault-introduction)
- [Defender for Storage](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-storage-introduction)
- [Suppress alerts from Defender for Cloud](https://learn.microsoft.com/azure/defender-for-cloud/alerts-suppression-rules)
- [Security alerts reference](https://learn.microsoft.com/azure/defender-for-cloud/alerts-reference)
- [Microsoft Sentinel in the Defender portal](https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal)
- [SOC optimization](https://learn.microsoft.com/azure/sentinel/soc-optimization/soc-optimization-access)
- [Monitor Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/monitor-key-vault)
- [Monitor Azure Blob Storage](https://learn.microsoft.com/azure/storage/blobs/monitor-blob-storage)
