# See your AI agents' traces in Application Insights

**A step-by-step guide to sending prompts, responses, tool calls and token counts from Microsoft Agent 365 agents into your own Application Insights, written for an engineer or admin who isn't a security specialist.**

Last verified: **December 13, 2026**. Agent activity sync and the Agents blade are in preview; portal labels, availability, licensing and behavior can change. This walkthrough combines the linked Microsoft documentation with a setup that was completed end-to-end in a lab tenant.

## Contents

1. [Quick checklist](#quick-checklist)
2. [The scenario](#1-the-scenario)
3. [How it works](#2-how-it-works)
4. [Common blockers](#3-common-blockers-and-why-they-happen)
5. [Step-by-step setup](#4-step-by-step-setup)
6. [Sequence diagrams](#5-sequence-diagrams)
7. [Example results](#6-example-results-what-each-platform-sends)
8. [Troubleshooting](#7-troubleshooting)
9. [Privacy, access and cost](#8-privacy-access-and-cost)
10. [Cheat sheet](#9-cheat-sheet)

## Quick checklist

- [ ] Application Insights resource with **OTLP support** turned on (Azure Monitor workspace attached)
- [ ] `Microsoft.Monitor` resource provider is **Registered** on the subscription
- [ ] **Traces endpoint** copied from *Overview → OTLP connection info* (ends in `/streams/Microsoft-OTLP-Traces/otlp/v1/traces`)
- [ ] **Monitoring Metrics Publisher** assigned to `Agent365Observability` (or `maven-prod`) on the linked **data collection rule**
- [ ] Sync created in **Agents → Settings → Agent activity sync** with the right agents, and *Include prompts and responses* decided on purpose
- [ ] A **fresh** agent conversation sent after the sync was saved, then checked under *Investigate → Agents*

> [!TIP]
> In one sentence: turn on OTLP in Application Insights, let the `Agent365Observability` identity write to its data collection rule, paste the *traces endpoint* into **Agents → Settings → Agent activity sync**, chat with an agent, and watch the run appear under **Application Insights → Investigate → Agents**.

## 1. The scenario

AI agents run across several platforms, and it is easy for their activity to become a black box. The goal of this setup is to make that activity **observable in a resource the organization owns**. For any agent, a technical team should be able to answer:

- Which agent ran, when, for how long, and did it succeed?
- What was asked (the prompt) and what came back (the response)?
- Which tools did it call, and how many **tokens** did it spend?
- Can the data live in the organization's *own* Azure Monitor, so SRE/ops teams can build dashboards (including Grafana) next to their other services?

### Example agents used in this guide

| Agent | Built with | What it illustrates |
|---|---|---|
| **Cold Chain Advisor** | Agent Builder in Microsoft 365 Copilot | Rich traces: model calls *with* token counts |
| **Sales Pipeline Analyst** | Copilot Studio | Prompts/responses and tool calls, including a prompt-injection test |
| **Launch FAQ Agent** | Copilot Studio | Simple Q&A traffic |

Agent 365 already uses this activity for the admin center, Purview and Defender. **Agent activity sync** sends a *copy* to a resource the organization owns, so it controls retention, access, queries and dashboards.

## 2. How it works

Think of it as a pipe with a locked door. Agents emit activity; Agent 365 forwards a copy over OpenTelemetry (OTLP/HTTP); Azure Monitor only accepts it from an identity that was explicitly allowed; Application Insights stores it; it can then be viewed in three ways.

```mermaid
flowchart LR
    A["1 · Your agents<br/>Agent Builder, Copilot Studio, Cowork"] --> B["2 · Agent 365<br/>Agent activity sync (OTLP/HTTP)"]
    B --> C{{"3 · The locked door<br/>Entra auth: Agent365Observability needs<br/>Monitoring Metrics Publisher on the DCR"}}
    C --> D["4 · Azure Monitor ingestion<br/>endpoint + DCR + Azure Monitor workspace"]
    D --> E["5 · Application Insights<br/>spans as dependencies / OTel tables"]
    E --> F["6 · Where you look<br/>Agents blade · Search / Logs · Grafana"]
```

**Two terms worth knowing:** **OTLP** is the OpenTelemetry Protocol, the standard way to ship traces. **DCR** is a *data collection rule*, the Azure object that decides what an endpoint accepts and where it goes, and the object that permission is granted on.

## 3. Common blockers (and why they happen)

Five issues account for most failed setups, listed in the order they typically appear.

### 1 · The form asks for a "Traces endpoint"

- **Symptom:** The Agent activity sync form asks for a *Traces endpoint*. The Application Insights **connection string** looks like the natural value to paste, but it is the wrong one.
- **Why:** The sync speaks OTLP, not the classic SDK ingestion protocol. It needs the OTLP URL, which lives under *Overview → OTLP connection info*.
- **Fix:** Copy **Traces Endpoint** from OTLP connection info. It ends in `/streams/Microsoft-OTLP-Traces/otlp/v1/traces`.

### 2 · OTLP connection info is missing

- **Symptom:** On an existing Application Insights resource, the Overview page shows no OTLP connection info, so there is no endpoint to copy.
- **Why:** OTLP needs an **Azure Monitor workspace** behind the resource. Resources created without *Enable OTLP support* don't have one.
- **Fix:** Create a *new* resource with **Enable OTLP support** (the documented path), or use **Turn on OTLP support** on the existing one.

> [!WARNING]
> Azure states that turning on OTLP **can't be undone** and that the resource then **can't be moved** between resource groups or subscriptions.

### 3 · Turning on OTLP fails validation

- **Symptom:** A validation error appears while enabling OTLP.
- **Why:** The subscription has never used Azure Monitor workspaces, so the `Microsoft.Monitor` **resource provider** isn't registered.
- **Fix:** Register the provider (*Subscriptions → Resource providers → Microsoft.Monitor → Register*), wait for "Registered", retry. Registration is a one-time, low-risk, subscription-level change.

### 4 · The door is locked: ingestion needs Entra authentication

- **Symptom:** Without the right role, *Test connection* fails, or the sync saves but **nothing arrives**.
- **Why:** OTLP ingestion is authenticated. Agent 365 writes as the service principal `Agent365Observability` (still named `maven-prod` in some tenants), which has no rights until some are granted.
- **Fix:** On the **data collection rule** linked to the resource (named like `managed-<resource>-dcr`), add the role **Monitoring Metrics Publisher** for that principal. Allow about 10 minutes for it to take effect.

### 5 · The sync is saved, yet the Agents blade shows "there may be no recent activity"

- **Symptom:** Right after saving, the sync shows no status or last activity, and *Application Insights → Agents* is empty.
- **Why:** A saved sync only forwards **new** activity. Role changes take minutes to propagate, and the blade defaults to the last 24 hours.
- **Fix:** Send a fresh message to a *synced* agent, wait a few minutes, and widen the time range. The sync list then shows **Status: Success** with a recent-activity timestamp.

> [!NOTE]
> After everything works, **token counts can still be 0 for some platforms**. That is not a setup error: those traces don't carry token attributes. See [Example results](#6-example-results-what-each-platform-sends).

## 4. Step-by-step setup

Roles required: **Global Administrator** in the Microsoft 365 admin center to create the sync; **Contributor/Owner** where the Application Insights resource lives; and **Owner / User Access Administrator / RBAC Administrator** on the data collection rule to assign the role.

### Step 1 · Turn on OTLP support in Application Insights

*Azure portal → the Application Insights resource*

- **New resource (recommended):** Create → choose subscription, resource group and *region* (traces are stored there) → tick **Enable OTLP support** → Review + create.
- **Existing resource:** Overview → **Turn on OTLP support** → pick the subscription and an Azure Monitor workspace (an existing one, or let Azure create a new one in the resource's region) → confirm.

> [!CAUTION]
> Irreversible. Azure says the opt-in can't be undone and the resource can't be moved between resource groups or subscriptions.

If validation fails with a provider error, register `Microsoft.Monitor`:

```bash
# Azure CLI (or use Portal → Subscriptions → Resource providers)
az provider register --namespace Microsoft.Monitor
az provider show --namespace Microsoft.Monitor --query registrationState -o tsv   # wait for: Registered
```

![Turn on OTLP support pane in Application Insights](images/01-otlp-support.jpg)

*"Turn on OTLP support" on an existing resource, including the irreversibility warning.*

**Done when:** the resource's *Overview* shows **OTLP connection info**.

### Step 2 · Copy the Traces endpoint

*Application Insights → Overview → OTLP connection info → "Click to view"*

Copy **Traces Endpoint** (not the connection string). The shape is:

```text
https://<dce-name>.<region>-1.ingest.monitor.azure.com/dataCollectionRules/<dcr-id>/streams/Microsoft-OTLP-Traces/otlp/v1/traces
```

The same panel shows the *Data collection rule* link, needed in the next step. The `dcr-…` value in the URL is its ID.

### Step 3 · Let Agent 365 write to the data collection rule

*Azure portal → the DCR → Access control (IAM) → Add role assignment*

1. Open the DCR from *OTLP connection info* (for example `managed-<resource-name>-dcr`, in the managed resource group).
2. **Access control (IAM) → Add → Add role assignment**.
3. **Role:** `Monitoring Metrics Publisher`.
4. **Members:** *User, group, or service principal* → search `Agent365Observability` (if absent, try `maven-prod`).
5. **Review + assign.**

CLI equivalent (replace the placeholders):

```bash
az role assignment create \
  --assignee-object-id <object-id-of-Agent365Observability> \
  --assignee-principal-type ServicePrincipal \
  --role "Monitoring Metrics Publisher" \
  --scope <full-resource-id-of-the-DCR>
```

> [!TIP]
> Least privilege: this role is scoped to *one DCR* and only allows publishing data to it. Don't grant it at subscription level.

> [!IMPORTANT]
> Don't skip this. Without it, nothing arrives, even though the sync can look fine in the admin center. Allow about 10 minutes to propagate.

### Step 4 · Create the sync in the Microsoft 365 admin center

*admin.cloud.microsoft → Agents → Settings → Agent activity sync → Set up storage*

1. **Name:** anything memorable (for example `appinsights`).
2. **Traces endpoint:** paste the value from step 2.
3. **Test connection:** a pass proves the endpoint and the role work together.
4. **Conditions:** choose *Agent name is…* and/or *Platform is…*. **No conditions means every agent in the tenant.**
5. **Include prompts and responses?** Decide deliberately (see [Privacy, access and cost](#8-privacy-access-and-cost)); the examples in this guide include them.
6. **Save.**

![Agent activity sync list showing the sync with Success status](images/02-sync-list.jpg)

*The saved sync in the list, with status **Success**.*

![Sync details pane: conditions, trace content Included, OTLP/HTTP format](images/03-sync-details.jpg)

*Details: **Trace content: Included**, the agents in the condition, format OTLP/HTTP. Conditions accept agent IDs as well as names.*

### Step 5 · Generate traffic and verify

*Chat with a synced agent → Azure portal → Application Insights → Investigate → Agents*

1. Send a new message to each synced agent (old chats are not back-filled).
2. Wait a few minutes, then open **Investigate → Agents**. Set the time range wide enough (for example 24 hours → 7 days).
3. Select **View Traces with Agent Runs**, open a run, and use **Agent conversation (Preview)** to read the prompt and response.

![Agents dashboard listing three agents with token counts and an invocations chart](images/04-agents-dashboard.jpg)

*The Agents dashboard: three agents, invocations over time (8 + 5 + 3).*

![End-to-end transaction details with an agent conversation, prompt and generated output](images/05-agent-conversation.jpg)

*End-to-end transaction details → **Agent conversation**: the user prompt, the agent's generated output and the run's duration (8.1 s). This example is a harmless prompt-injection test that the agent refused.*

**Prefer queries? Use Logs.** Microsoft's documentation points to the `OTelSpans` table. The same spans can also surface as `dependencies` rows, so this query works regardless of table:

```kusto
// What did each agent send, and do the spans carry token counts?
let spans = union requests, dependencies, traces | where timestamp > ago(24h);
let runs  = spans
  | extend Agent = tostring(customDimensions["gen_ai.agent.name"])
  | where Agent startswith "<your agent name prefix>"
  | distinct operation_Id, Agent;
spans
| join kind=inner runs on operation_Id
| extend Op     = tostring(customDimensions["gen_ai.operation.name"]),
         Input  = tolong(customDimensions["gen_ai.usage.input_tokens"]),
         Output = tolong(customDimensions["gen_ai.usage.output_tokens"])
| summarize Spans = count(), WithInput = countif(isnotnull(Input)), WithOutput = countif(isnotnull(Output)) by Agent, Op
| order by Agent asc, Op asc
```

![Logs query returning InvokeAgent rows](images/06-logs-invokeagent.jpg)

*Logs: the agent's `InvokeAgent` spans as rows.*

### Step 6 · Read token usage, and what to expect in Grafana

*Application Insights → Agents → Dashboard → Token consumption · "Explore in Grafana"*

Select an agent in *Filter by agent*, then scroll to **Token consumption**: by model, input vs output, per invocation, cached vs uncached.

![Input vs output tokens chart](images/07-tokens-input-output.jpg)

*Cold Chain Advisor: **781.79k input**, **7.48k output** tokens, *Internal* model total **789.27k**.*

![Cached vs uncached input tokens](images/08-tokens-cached.jpg)

*Cached vs uncached input: **764.77k uncached, 0 cached**.*

> [!WARNING]
> **Grafana tiles can disagree with the portal.** A prebuilt dashboard tile such as *Total Input Tokens* can show 0 while the Application Insights portal shows real counts, because each tile runs its own query against a specific data source. Before trusting a tile, use its *"View query in Azure Portal"* link and run that query in Logs. Also make sure Grafana's managed identity has the **Monitoring Reader** role and that the data source is set to *Logs* on the correct Log Analytics workspace.

## 5. Sequence diagrams

### A · Setup: who does what, in order

```mermaid
sequenceDiagram
    autonumber
    actor Admin as You (admin)
    participant Azure as Azure (App Insights + DCR)
    participant RBAC as Entra / Azure RBAC
    participant A365 as M365 admin center · Agent 365

    Admin->>Azure: Register Microsoft.Monitor (only if missing)
    Admin->>Azure: Turn on OTLP support (irreversible)
    Note right of Azure: Creates Azure Monitor workspace,<br/>ingestion endpoint and a DCR
    Azure-->>Admin: Traces endpoint (copy it)
    Admin->>RBAC: On the DCR: grant "Monitoring Metrics Publisher" to Agent365Observability
    Note right of RBAC: Skip this and no data arrives.<br/>Allow ~10 min to propagate.
    Admin->>A365: Set up storage: name + traces endpoint + conditions + include-content choice
    A365->>Azure: Test connection (OTLP call, authenticated as Agent365Observability)
    Azure-->>A365: Accepted (or 403 if the role is missing)
    A365-->>Admin: Save → sync listed with Status: Success
```

### B · Runtime: what happens when someone chats with an agent

```mermaid
sequenceDiagram
    autonumber
    actor User as User / You
    participant Agent
    participant A365 as Agent 365 sync
    participant DCR as Azure DCR
    participant AI as Application Insights

    User->>Agent: Prompt
    Agent->>A365: Emits activity: invoke_agent · chat (model + tokens, if reported) · execute_tool
    A365->>DCR: OTLP/HTTP traces (Entra token for Agent365Observability)
    DCR->>AI: Stored as spans
    Note over DCR,AI: Typically within a few minutes.<br/>Only NEW activity is forwarded.
    AI-->>User: Read it: Agents blade · Search / Logs · Grafana
```

Prompts and responses only appear if *include content* was on for the sync.

## 6. Example results: what each platform sends

Once the pipeline works, agents built on different platforms show different levels of detail. This table uses the three example agents over a 24-hour window.

| Agent | Span types received (24 h) | Token counts on spans? | Portal shows |
|---|---|---|---|
| **Cold Chain Advisor** (Agent Builder) | 59 × `chat`, 10 × `execute_tool`, 5 × `invoke_agent` | **Yes**: all 59 `chat` spans had input and output tokens | 789.27k tokens (input 781.79k / output 7.48k) |
| **Sales Pipeline Analyst** (Copilot Studio) | 8 × `invoke_agent`, 2 × `execute_tool` | **No**: none of the spans | 0 tokens ("no data" in token charts) |
| **Launch FAQ Agent** (Copilot Studio) | 3 × `invoke_agent`, 9 × `execute_tool`, 7 × `output_messages` | **No**: none of the spans | 0 tokens |

**Zero tokens ≠ zero usage.** It means the platform didn't report token attributes on those spans. Microsoft's documentation says the same: *"Some fields, such as user or token counts, are empty — the agent's platform doesn't send that field. This behavior is expected."* Prompts, responses, tool calls, durations and success/failure are visible for all three.

## 7. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| No "OTLP connection info" on Overview | OTLP support was never turned on | Turn it on (irreversible) or create a new resource with *Enable OTLP support*. |
| "Turn on OTLP" fails validation | `Microsoft.Monitor` provider not registered | Register it, wait for *Registered*, retry. |
| Test connection fails | Wrong endpoint (for example the connection string) or role missing | Re-copy *Traces Endpoint*; re-check *Monitoring Metrics Publisher* on the DCR. |
| Saved, but nothing in Application Insights | Role missing/not propagated, no matching agent activity yet, or time range too short | Assign role → wait ~10 min → chat with a *synced* agent → widen range to 7 days. |
| Agent isn't listed in the Agents blade | Not in the sync's conditions | Edit the sync, add the agent (name or ID), save, then send a new message. |
| Can't find `Agent365Observability` when assigning the role | Tenant still uses the old name | Search `maven-prod`. |
| No prompts/responses shown | "Include prompts and responses" was off, or the platform doesn't send them | Edit the sync to include content (mind privacy), then generate a new conversation. |
| Token charts empty for one agent | That platform doesn't send token attributes | Expected. Verify with the KQL in step 5. Use an agent that reports tokens when token counts are required. |
| Grafana tiles show 0 but the portal shows tokens | Dashboard query or data-source mismatch | Open the tile's query and run it in Logs; check the Grafana identity has *Monitoring Reader* and the data source targets the right workspace. |
| "You can't add another sync" | 10-sync limit | Delete one or add conditions to an existing sync. |

## 8. Privacy, access and cost

> [!CAUTION]
> **Content is sensitive.** "Include prompts and responses" sends what people typed and what the agent answered (and, depending on settings, tool inputs/outputs) to the Azure resource. When an agent reports user identity, **user IDs and emails** are included too. Limit who can read the Application Insights resource and its workspace.

- **Scope the sync.** No conditions means **all agents** in the tenant. Start with a short, named list of agents and add more deliberately.
- **Costs.** Ingestion and retention are billed to the Azure subscription (Application Insights / Log Analytics / Azure Monitor). Agent 365 itself keeps observability data for 30 days.
- **Preview feature.** Agent activity sync and the Agents blade's conversation view are in preview: UI and behavior can change. Re-check Microsoft's documentation before relying on a specific screen or option.

## 9. Cheat sheet

**Where things live**

| What | Where |
|---|---|
| OTLP endpoint | App Insights → Overview → *OTLP connection info* |
| Permission | DCR → *Access control (IAM)* |
| Sync | M365 admin center → Agents → Settings → *Agent activity sync* |
| Runs & tokens | App Insights → Investigate → *Agents* |
| Raw data | App Insights → *Logs* / *Search* |
| Dashboards | Agents blade → *Explore in Grafana* |

**Names you'll meet**

| Name | Meaning |
|---|---|
| `Agent365Observability` | Service principal that writes the data (`maven-prod` in some tenants) |
| `Monitoring Metrics Publisher` | The role it needs on the DCR |
| `Microsoft.Monitor` | Resource provider that must be registered |
| `…/Microsoft-OTLP-Traces/otlp/v1/traces` | Tail of the correct endpoint |
| `gen_ai.usage.input_tokens` | Span attribute for token counts (when reported) |

## Sources

- [Sync agent activity to Azure Monitor (preview)](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/sync-agent-activity-azure-monitor): Microsoft Learn
- [Monitor AI agents with Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/agents-view): Microsoft Learn
- [Environment-level telemetry for Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-environment-level-agent-telemetry): an alternative route; token attributes aren't documented there
- [Grafana + OpenTelemetry + Application Insights](https://learn.microsoft.com/en-us/azure/managed-grafana/grafana-opentelemetry-app-insights): Microsoft Learn

---

Screenshots are from a synthetic sample tenant. Tenant, subscription and account identifiers, agent IDs and ingestion endpoints are redacted. Microsoft preview features change; check the linked documentation for current behavior.
