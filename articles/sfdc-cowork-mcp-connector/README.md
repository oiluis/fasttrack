# Connect Salesforce to Microsoft Cowork using a hosted MCP server

**A step-by-step, read-only pilot: from Salesforce OAuth setup to a two-slide PowerPoint built from live CRM data.**

Last verified: **September 27, 2026**. Portal labels, availability, licensing, and service policies can change. This walkthrough combines the linked vendor documentation with a successfully completed Developer Edition lab.

## 1. Requirements: check these before configuring anything

> **Salesforce licensing matters.** An administrator login and a successful OAuth sign-in do not establish that your org is entitled to use the APIs or Salesforce Hosted MCP Servers.
>
> - Salesforce's small-business pricing comparison lists **Web Services API as not included in Starter** and **an add-on for Pro**. Do not assume a Starter or an unmodified Pro subscription is sufficient.
> - Salesforce's hosted MCP troubleshooting guidance requires an **API-enabled org**, with examples including Developer Edition, Enterprise, and Professional with API access enabled.
> - Salesforce states that Hosted MCP Servers are intended for customers with **Flex Credits**, and server usage **may be billed**. Confirm hosted MCP availability, credit entitlement, and usage costs with Salesforce.
> - This walkthrough succeeded in a newly provisioned **free Developer Edition lab**. That is evidence for this lab, **not a promise of unlimited free MCP usage or identical entitlements in every Developer org**.
>
> Sources: [Salesforce pricing](https://www.salesforce.com/small-business/pricing/), [connection prerequisites](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/connection-issues.html), and [Hosted MCP overview and billing notice](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html).

| Requirement | What to have ready |
| --- | --- |
| Salesforce environment | An API-enabled org with Salesforce Hosted MCP Servers available and the necessary usage entitlement. For an isolated evaluation, start at the [Developer Edition signup](https://www.salesforce.com/products/free-trial/developer/) and confirm the features provisioned for your org. |
| Salesforce setup permissions | An authorized administrator who can create an External Client App, configure OAuth, and activate a hosted MCP server. |
| Salesforce runtime permissions | A named test user with API access and appropriate object, field, and record access. Counts and results reflect **that user's visibility**, not necessarily every record in the org. |
| Microsoft administration | A **Global Administrator or AI Administrator**, plus access to the [Teams Developer Portal](https://dev.teams.microsoft.com/). Use the least-privileged role supported for your administrative work. |
| Microsoft licensing and features | Appropriate Microsoft 365 Copilot licensing and **Cowork access enabled and available in your tenant**. Check the [current licensing requirements](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-licensing) and your tenant's feature availability; a license alone does not guarantee every rollout feature is visible. |
| Output storage | A working OneDrive account and permission to create and open PowerPoint files. |
| Pilot data | A small, approved set of Salesforce sample Accounts. This lab already contained sample data; no records needed to be seeded. |
| Governance | Approval for Salesforce data to be retrieved into Microsoft for processing and for the resulting presentation to be saved in OneDrive. Review both providers' applicable terms and your organization's policies. |
| Credential handling | An approved secret store and permission to store the Salesforce client secret in Microsoft's OAuth configuration. Never place secrets, tokens, or authorization codes in prompts, screenshots, source control, or public token-decoding websites. |

Do not proceed if the required Salesforce MCP settings or Microsoft connector/Cowork features are unavailable. Resolve licensing, permissions, or feature availability first rather than repeatedly changing OAuth settings.

## 2. What you will build

Cowork will call Salesforce's **read-only SObject Reads MCP server**, using a Salesforce named user's OAuth authorization. The Microsoft 365 federated connector references an OAuth configuration stored through the Teams Developer Portal. Cowork then uses the retrieved data to create a PowerPoint in OneDrive.

There are three separate administrative objects:

| Object | Where it lives | Purpose |
| --- | --- | --- |
| External Client App | Salesforce | Issues the Consumer Key/Secret and defines permitted callbacks, scopes, and OAuth policies. |
| OAuth client registration | Teams Developer Portal | Stores the client credentials and Salesforce OAuth endpoints. Produces the **OAuth client registration ID**. |
| Custom federated connector | Microsoft 365 admin center | Binds the MCP endpoint to that OAuth registration and makes the connector available to an approved audience. |

The user then installs/enables the resulting plugin and connects it in Cowork.

**Scope:** This is **Microsoft Cowork / Microsoft 365 Copilot**, not GitHub Copilot App. It does not configure GitHub Copilot, enable write operations, or prove that Salesforce record creation/update/delete is supported through this federated connector. Microsoft's custom federated connector guidance calls for read-only tools.

The screenshots below are actual captures from the successful lab, not mockups. Browser chrome and unrelated content have been cropped; dark labeled blocks irreversibly obscure identifiers. No checkbox states, result counts, or Account names were changed.

## 3. Record the right URLs and identifiers

Use this worksheet to avoid mixing up Salesforce credentials, Microsoft registration IDs, and endpoints.

| Value | What to use |
| --- | --- |
| Salesforce My Domain | `<YOUR_SALESFORCE_MY_DOMAIN>` means the **hostname only**, for example `your-org.develop.my.salesforce.com`. Copy your actual Salesforce login/application hostname, preserving any `.develop` or sandbox components. |
| Salesforce Consumer Key | `<SALESFORCE_CONSUMER_KEY>`; becomes Microsoft's **Client ID**. |
| Salesforce Consumer Secret | `<SALESFORCE_CONSUMER_SECRET>`; becomes Microsoft's **Client secret**. Store securely, not in this worksheet. |
| Microsoft callback | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` |
| Read-only MCP endpoint, non-sandbox org | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-reads` |
| Read-only MCP endpoint, sandbox/scratch org | `https://api.salesforce.com/platform/mcp/v1/sandbox/platform/sobject-reads` |
| Microsoft OAuth registration ID | `<TEAMS_OAUTH_REGISTRATION_ID>`; generated **after saving** the Teams registration. |
| Pilot audience | `<PILOT_USER>` or a narrowly scoped pilot group. |

**The MCP endpoint is not your My Domain.** The shared `api.salesforce.com` endpoint hosts the tools; the OAuth authorization determines which Salesforce org and user they operate against.

Developer Edition is not automatically a sandbox: the Developer org in this walkthrough used the **non-sandbox endpoint**. Copy the server URL from Salesforce after activation rather than guessing.

Use your My Domain for these OAuth URLs:

```text
Authorization:
https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/authorize

Token:
https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/token

Refresh:
https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/token
```

Do **not** use the `my.salesforce-setup.com` administration hostname for those OAuth endpoints. The Microsoft callback is shared across plugins and providers; do not append a tenant ID or replace it with the Cowork home page.

## 4. Create the Salesforce External Client App

### Open the correct manager

1. Sign in to the intended Salesforce org as an authorized administrator.
2. Open **Setup**.
3. In **Quick Find**, enter **external client**.
4. Select **External Client App Manager**.
5. Select **New External Client App**.

Use an **External Client App**, not a legacy Connected App. Salesforce's Hosted MCP documentation explicitly requires an External Client App. Scratch orgs have a different packaging-based setup; the direct UI procedure here was performed in Developer Edition.

![Salesforce External Client App Manager with the enabled lab app and the New External Client App button](images/01-salesforce-external-client-app.png)

*Figure 1. The manager after creation. The contact email is redacted. “All users can self-authorize” was the lab policy, not a recommendation for an unrestricted production deployment.*

### Fill the basic information and OAuth settings

| Field | Lab value or customer guidance |
| --- | --- |
| External Client App Name | `Cowork Salesforce MCP` |
| API Name | `Cowork_Salesforce_MCP` |
| Contact Email | Your approved integration owner or monitored administrative mailbox. |
| Distribution State | `Local` for this single-org pilot. |
| API / Enable OAuth Settings | Expand the section and enable OAuth. |
| Callback URL | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` |
| Selected OAuth scopes | **Access Salesforce hosted MCP servers (`mcp_api`)** and **Perform requests at any time (`refresh_token, offline_access`)**. |

Move the two scopes into **Selected OAuth Scopes**. They must be selected, not merely visible in the available list. The Salesforce UI groups `refresh_token` and `offline_access` in one option; the Microsoft scope field used below is `mcp_api, refresh_token`.

Do not add `full` or `api` just to make this example work. Neither was selected in the successful lab. The org and user still need API access: org/user API permissions and OAuth scope names are different controls.

![Saved Salesforce OAuth settings showing the Microsoft callback and the selected refresh-token and MCP scopes](images/02-salesforce-oauth-scopes.png)

*Figure 2. Saved OAuth settings. The screenshot also contains an optional local diagnostic callback below the Microsoft callback. The complete Microsoft callback is printed in the table because the UI wraps it.*

**Optional diagnostic callbacks:** Our local diagnostic temporarily used `http://localhost:8787/callback`. Cowork does not require it. Add such a URL only if your approved diagnostic actually uses it; preserve the Microsoft callback on its own line. Postman has its own callbacks, described in section 6.

### Set the security options accurately

Salesforce's current [Hosted MCP setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) says to enable **JWT-based access tokens for named users**, leave support-controlled requirements intact, and deselect other changeable security options for its starting configuration.

The following are the **saved, working lab values**, independently checked after the end-to-end test:

| Security setting | Observed lab value | Important distinction |
| --- | --- | --- |
| Issue JSON Web Token (JWT)-based access tokens for named users | **On** | This controls the access-token format needed here. |
| Require Proof Key for Code Exchange (PKCE) | **On** | Marked support-controlled in this org. PKCE is also enabled in Microsoft. |
| Enable Refresh Token Rotation | **On** | Marked support-controlled; preserve it. Test later refresh/reconnection behavior before production rollout. |
| Limit Idle Refresh Token Time-to-Live (TTL) to 30 Days | **On** | Marked support-controlled; this is an **idle TTL**, not a claim that every token has a fixed 30-day lifetime. |
| Require secret for Web Server Flow | **Off** | Microsoft still supplied the stored client secret. **Supplying** a secret and Salesforce **requiring** one are separate settings. |
| Require secret for Refresh Token Flow | **Off** | This is the observed baseline, not a general instruction to weaken an existing customer policy. |
| Enforce Refresh Token IP Allowlist | **Off** | Evaluate network restrictions separately with verified Microsoft egress requirements. |

![Salesforce Security settings showing JWT access tokens, PKCE, refresh-token rotation and idle TTL enabled](images/03-salesforce-security.png)

*Figure 3. The actual successful settings. Both “Require secret” checkboxes are unchecked. Do not change support-controlled settings to imitate a different screenshot or tutorial.*

Leave **Introspect all Tokens** and **Configure ID token** off for this baseline. The additional **Flow Enablement** options were also off: Client Credentials, Authorization Code and Credentials, Device, JWT Bearer, and Token Exchange.

**Do not confuse “Enable JWT Bearer Flow” with “Issue JWT-based access tokens for named users.”** This integration uses an interactive OAuth authorization-code flow with PKCE; enabling the separately named JWT Bearer Flow is not the same requirement.

If organizational policy requires secret enforcement, do not relax it without approval. Salesforce documents **Require Secret for Web Server Flow** as optional hardening for confidential/web clients. Evaluate that policy with Microsoft's server-side secret storage, then retest authorization and refresh. That hardened combination was **not** the exact baseline demonstrated here.

### Create, retrieve credentials, and confirm user access

1. Select **Create**.
2. Open the created app and select **Settings**.
3. Under **OAuth Settings**, select **Consumer Key and Secret**. Complete any Salesforce verification personally.
4. Copy the Consumer Key and Consumer Secret directly into your approved secure handling process.
5. Confirm that the app is **Enabled** and that the pilot user is permitted by its OAuth policies.

Salesforce documents that a new External Client App can take **up to 30 minutes** to become operational. Allow propagation rather than immediately creating duplicates.

For this isolated lab, the authorization policy was **All users can self-authorize**, and the test user was an administrator. For production, use an approved-user policy and an appropriately scoped permission set; grant only the required Salesforce object/field/record access and API permissions. A Microsoft pilot assignment does not grant missing Salesforce permissions.

**Checkpoint:** You have an enabled External Client App, the two scopes, the exact Microsoft callback, JWT access-token issuance enabled, and securely held credentials.

## 5. Activate Salesforce's read-only hosted MCP server

Creating an OAuth app is **not enough**. The hosted server also needs to be active in the target org.

1. In Salesforce **Setup**, enter **MCP** in **Quick Find**.
2. Open **Integrations > API Catalog > MCP Servers**.
3. Select **Salesforce Servers**.
4. Open **SObject Reads**.
5. Review the hosted MCP usage/credit implications and obtain the required approval.
6. Select **Activate**.
7. Confirm **Server Status: Active** and copy the **Server URL**.

Do not use **External Servers** or **Agentforce Registry > Registered MCP Servers** for this step. Those are different configuration surfaces; this walkthrough activates a Salesforce-hosted server that Microsoft will call.

![Active Salesforce SObject Reads server with six tools and the complete shared MCP URL](images/04-salesforce-active-sobject-reads.png)

*Figure 4. The active SObject Reads server. The API name is `platform.sobject-reads`; the URL includes `/platform/sobject-reads`.*

The server exposed six tools in this lab:

| Tool | Purpose |
| --- | --- |
| `getUserInfo` | Identify the authorized Salesforce user/context. |
| `getObjectSchema` | Inspect the available object schema. |
| `soqlQuery` | Query records using SOQL. |
| `find` | Search records. |
| `listRecentSobjectRecords` | Retrieve recent records. |
| `getRelatedRecords` | Retrieve related records. |

The `mcp_api` scope is not inherently read-only. The read-only tool surface here comes from **SObject Reads**, together with Salesforce's user permissions. Do not substitute `sobject-all` or activate write-capable tools for this federated-connector pilot.

**Checkpoint:** SObject Reads is active and you have copied its exact URL.

## 6. Optional: prove Salesforce works before involving Microsoft

This checkpoint separates a Salesforce/OAuth problem from a Microsoft connector problem. A successful login alone is insufficient: verify that the **MCP server accepts the token and executes a real query**.

### Reproducible manual option: Postman

Use Salesforce's [Configure Postman](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/postman.html) instructions and an organization-approved Postman environment. Keep tokens and secrets out of shared collections, exports, and synchronized workspaces.

1. Create an **MCP** request, choose **HTTP** rather than STDIO, and enter the SObject Reads endpoint.
2. Choose **OAuth 2.0**, add authorization to **Request Headers**, and use **Bearer**.
3. Select **Authorization Code (With PKCE)** and **SHA-256**.
4. Use the Salesforce authorization/token URLs from section 3 and the Consumer Key.
5. Use scope `mcp_api refresh_token` and **Send client credentials in body**. Supply a client secret only as required by your approved app/client policy; Salesforce's basic PKCE-only Postman example leaves it blank.
6. Check Postman's actual callback. Add that exact callback to the External Client App **without removing the Microsoft callback**. Salesforce documents `https://oauth.pstmn.io/v1/callback` for desktop Postman and `https://oauth.pstmn.io/v1/browser-callback` for web Postman.
7. Get a new token, sign in to the intended org, review the grant, and select **Use Token** when offered.
8. Connect to MCP, list its tools, and run a read-only Account count.

### What the successful local diagnostic established

In this lab, a small local Python diagnostic used PKCE, OAuth state validation, hidden secret input, and an in-memory token. It verified the returned instance against the intended org, initialized MCP, listed tools, and queried Accounts. It did not persist credentials or tokens.

The progression was:

```text
OAuth authorization-code exchange: successful
MCP initialize: successful; protocol 2025-03-26
MCP tools/list: successful; 6 tools
READ-ONLY MCP QUERY VERIFIED
Account count: 13
```

This is the lab's observed output, not a mandatory protocol version or expected customer count. A client should negotiate a supported protocol version.

**Inspect the live tool schema.** In this lab, `soqlQuery` required an argument named **`q`**, even though a public reference used `query`. The successful `tools/call` parameters were:

```json
{
  "name": "soqlQuery",
  "arguments": {
    "q": "SELECT COUNT(Id) accountCount FROM Account"
  }
}
```

This is the parameters object for an MCP tool call, not a complete standalone HTTP request. Prefer the schema returned by `tools/list` for your server version.

The aggregate result contained `accountCount: 13.0`. An integral numeric value can appear with a decimal point. Also, `totalSize: 1` for this query means **one aggregate result row**, not one Account.

**Checkpoint:** A fresh token can initialize MCP, enumerate tools, and return a live Account count. If this fails, fix Salesforce before creating more Microsoft registrations.

## 7. Register Salesforce OAuth in the Teams Developer Portal

1. Open the [Teams Developer Portal](https://dev.teams.microsoft.com/tools/oauth-configuration) in the intended Microsoft 365 tenant.
2. Select **Tools > OAuth client registration**.
3. Select **New OAuth client registration** or **Register client**, depending on whether registrations already exist.
4. Complete the following fields.

| Portal field | Value |
| --- | --- |
| Registration name | `Salesforce Developer MCP` for this lab; use a clear environment-specific name. |
| Base URL | `https://api.salesforce.com/platform/mcp/v1/platform/sobject-reads` for this non-sandbox lab. For another org type, use the exact URL copied in section 5. |
| Restrict usage by organization | **My organization only** for this single-tenant pilot. |
| Restrict usage by Teams app | **Any Teams app**. The tested UI appended “for testing and store validation only”; see the MCP-specific warning below. |
| Client ID | `<SALESFORCE_CONSUMER_KEY>` |
| Client secret | `<SALESFORCE_CONSUMER_SECRET>` |
| Authorization endpoint | `https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/authorize` |
| Token endpoint | `https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/token` |
| Refresh endpoint | `https://<YOUR_SALESFORCE_MY_DOMAIN>/services/oauth2/token` |
| Scope | **`mcp_api, refresh_token`** in this portal's comma-separated field. |
| Enable Proof Key for Code Exchange (PKCE) | **On** |
| Client password authentication method | **Request body parameters (default)** |

**Use the complete MCP URL as Base URL, not just `https://api.salesforce.com`.** It must match the endpoint the connector will call.

Microsoft's current [OAuth guidance](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication-oauth) explicitly says to select **Any Teams app** for an MCP server. Binding the configuration to an **Existing Teams app** can allow provisioning to finish but cause subsequent tool calls to return 404. Restrict the Microsoft organization and pilot audience separately.

![Teams OAuth registration with the complete MCP Base URL and My organization only selected](images/05-teams-oauth-registration.png)

*Figure 5. Saved Teams registration. The generated OAuth registration ID is redacted.*

![Teams OAuth endpoints, comma-separated scopes, enabled PKCE and request-body client authentication](images/06-teams-oauth-endpoints.png)

*Figure 6. The saved endpoint/authentication settings. Dark masks hide the secret field and the lab-specific HTTPS/My Domain portions; the reusable full URL templates are in the table above.*

5. Review the credential-storage implications, then select **Save**.
6. Copy the generated **OAuth client registration ID** into your approved configuration record as `<TEAMS_OAUTH_REGISTRATION_ID>`.

That ID references Microsoft's stored authentication configuration. It is **not** the Salesforce Consumer Key, Salesforce org ID, or Microsoft connector/plugin ID. For the admin-center flow below, paste it into the connector form; no hand-written manifest is required.

**Checkpoint:** The registration is saved with the complete MCP endpoint and correct My Domain, and you have the new Microsoft OAuth registration ID.

## 8. Create the Microsoft 365 custom federated connector

### Navigate to the MCP option

1. Open the [Microsoft 365 admin center](https://admin.cloud.microsoft/#/copilot/connectors).
2. Select **Copilot > Connectors > Gallery**.
3. Under **Created by your org**, find **Create a new connector** and select **Add**.
4. On the custom connector page, choose **Connect to MCP server > Add**.

Choose **Connect to MCP server**, not a separate Salesforce sync/indexing connector or **Sync from data source**. This walkthrough uses live, federated MCP access.

### Fill the connector form

| Field | Lab value or customer guidance |
| --- | --- |
| Display name | `Salesforce Developer MCP` |
| Description | For example: `Read-only Salesforce pilot: query Accounts, Contacts, Leads, and Opportunities available to the signed-in Salesforce user.` |
| MCP endpoint URL | The exact SObject Reads URL used as the Teams registration's **Base URL**. |
| Developer name | The lab entered `Salesforce` for the hosted server provider. Use accurate ownership information for your organization's custom connector. |
| Website URL | `https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/` |
| Privacy policy URL | `https://www.salesforce.com/company/legal/privacy/` |
| Terms of use URL | `https://www.salesforce.com/company/legal/` |
| Authentication type | **OAuth 2.0** |
| OAuth registration ID | `<TEAMS_OAUTH_REGISTRATION_ID>` from section 7. |

The provider label is descriptive metadata, not proof that Salesforce or Microsoft publishes, certifies, or supports your particular custom connector. Have the appropriate owner review the metadata and legal links before broader distribution.

![Microsoft Connect to MCP server form with provider information and OAuth 2.0 in the authentication menu](images/07-microsoft-create-federated-connector.png)

*Figure 7. The actual creation form, captured while choosing OAuth 2.0. Long URLs are visually truncated in the controls; use the complete values above.*

### Authorize, create, and restrict rollout

1. After entering the OAuth registration ID, select **Authorize**.
2. Sign in to the intended Salesforce org/user if prompted.
3. Review the requested access, including hosted MCP access and ongoing access through refresh tokens. Approve only if it matches your authorized pilot.
4. Return to the connector form. In the successful lab, **Authorize** changed to **Edit** after authorization.
5. Review the connector's terms and data-retrieval notice. An authorized administrator must accept the applicable terms.
6. Select **Create** (some documented/UI variants label the completion action **Save**).
7. Confirm the creation-success message and find the connector under **Your Connections**.
8. Open its details and immediately check **Staged rollout**. The lab creation defaulted to everyone; do not assume it is already limited.
9. Select **Change**, choose selected users/groups, add `<PILOT_USER>` or the pilot group, and save.
10. Confirm **Ready** and **Visible to selected users**.

![Microsoft connector details showing Ready, selected-user rollout and the SObject Reads MCP endpoint](images/08-microsoft-ready-pilot-rollout.png)

*Figure 8. The completed connector with restricted rollout. In this lab only the pilot administrator was assigned.*

Microsoft's documentation says connector changes can take **up to 15 minutes** to take effect; the observed creation UI also advised allowing **up to 30 minutes** before testing. These are propagation allowances, not a guarantee that every failure will resolve by waiting.

The lab's saved description became a generic “is an MCP based connector” description. Review it after creation; a meaningful description can help users choose the correct connector.

**Data boundary:** Federation is not a bulk Salesforce indexing job, but it does not mean “data never leaves Salesforce.” Results are retrieved into Microsoft for processing, and the generated PowerPoint is stored in OneDrive, subject to your applicable Microsoft 365 controls.

## 9. Install, enable, and connect the plugin in Cowork

1. Open [Microsoft Cowork](https://m365.cloud.microsoft/cowork) as the assigned pilot user.
2. Open the plugin/customization area and find **Salesforce Developer MCP**, using the name chosen above.
3. Open the plugin and select **Install**.
4. Confirm that it is **Enabled**.
5. Select **Connect** for its MCP server, complete Salesforce sign-in/consent if requested, and return to Cowork.
6. A **Disconnect** action indicates a connected UI state. The live query in the next section is the actual functionality check.

![The Salesforce Developer MCP plugin in Cowork before installation](images/09-cowork-install-plugin.png)

*Figure 9. The plugin's pre-installation page. “Created by Salesforce” reflects the provider metadata entered in the custom connector form, not a marketplace certification.*

**Avoid stale connectors during the pilot.** If an older Salesforce plugin is installed and enabled, Cowork may attempt to authenticate it when starting a task even if your prompt names the new plugin. That happened in this lab: an obsolete Starter-org plugin blocked the new task. Disabling **only that old plugin in Cowork**, with approval, allowed the successful task to proceed. We did not delete its Salesforce app or Microsoft registrations.

Do not disable a connector that other workflows still require without understanding the impact.

## 10. Prove the integration with a real two-slide PowerPoint

For this exact demonstration, use a small lab dataset whose Account list can fit legibly on one slide. In a large customer org, use an approved subset or redesign the output: thousands of Accounts cannot be represented legibly on one slide.

Paste the following as **one prompt**, replacing the plugin name if you used a different one:

> Use only the Salesforce Developer MCP plugin for Salesforce access. Work read-only: do not create, update, or delete any Salesforce records. Identify the connected Salesforce organization and user using available tools, and report any identity details that cannot be verified rather than guessing. Query live counts of Accounts, Contacts, Leads, and Opportunities. Retrieve every Account visible to this user, including Id, Name, Industry, and BillingCountry, following all result pages. Reconcile the number of distinct Account IDs retrieved with the live Account count; if the numbers differ, explain and resolve the discrepancy before claiming completeness. Do not invent values for blank fields. Create and save a PowerPoint with exactly two slides: slide 1, the four live counts plus a concise Account summary and reconciliation result; slide 2, every retrieved Account name with Industry and BillingCountry, alphabetically arranged in readable columns. Include the source context and retrieval timestamp. Use only live tool results, not web search or remembered CRM data. If the complete Account list will not fit legibly on one slide, stop and report that limitation rather than omitting Accounts or silently adding slides. Return the PowerPoint link and state the retrieved Account count.

The underlying SOQL checks can include:

```sql
SELECT COUNT(Id) accountCount FROM Account
SELECT COUNT(Id) contactCount FROM Contact
SELECT COUNT(Id) leadCount FROM Lead
SELECT COUNT(Id) opportunityCount FROM Opportunity
SELECT Id, Name, Industry, BillingCountry FROM Account ORDER BY Name, Id
```

These are separate queries. Pagination and result shape depend on the live tool schema. Do not add an arbitrary `LIMIT` and then label the resulting subset “all Accounts.”

### What happened in the successful lab

| Evidence | Observed result |
| --- | --- |
| Live Account count | **13** |
| Live Contact count | **20** |
| Live Lead count | **22** |
| Live Opportunity count | **31** |
| Account reconciliation | **13 distinct Accounts retrieved**, matching the count query. The complete list fit in one response. |
| Output | **Salesforce Developer Lab.pptx**, saved in OneDrive. |
| Presentation inspection | The actual downloaded file contained **exactly two slides**, with the four counts and all 13 Account names. Both actual preview slides were inspected. |
| Salesforce mutations | **None.** Existing sample data was sufficient; no records were created, updated, or deleted. |

These counts belong to this lab's sample dataset. Your org and user permissions will produce different values.

![Actual Cowork-generated first slide showing counts of 13 Accounts, 20 Contacts, 22 Leads and 31 Opportunities](images/10-cowork-powerpoint-crm-snapshot.png)

*Figure 10. The real first slide in the Office preview, cropped from Cowork. Only the lab org name/ID has been masked.*

![Actual second slide listing all 13 sample Salesforce Accounts in two columns](images/11-cowork-powerpoint-all-accounts.png)

*Figure 11. The real second slide. These are Salesforce lab/sample Accounts; the source org name/ID is masked.*

Do not accept only a “Connected” badge, a plausible-looking summary, or a PowerPoint link as evidence. Check live tool activity, correct source context, count/list reconciliation, file existence, and the actual two-slide contents.

## 11. Troubleshooting: isolate the failing layer

| Symptom | What it establishes | Next action |
| --- | --- | --- |
| OAuth succeeds, but MCP initialization returns **401 `Invalid token`** | The authorization server issued a token; the resource server rejected it. It does **not** identify one universal root cause. | Check API-enabled edition/entitlement, correct org and endpoint, `mcp_api`, JWT-based named-user token issuance, token freshness, and ECA propagation. Run an independent read-only MCP test. |
| MCP returns **404 `Server definition not found for: sobject-reads`** | In this lab, the Developer org had not activated the server. | Open **API Catalog > MCP Servers > Salesforce Servers > SObject Reads**, activate with approval, and retry with the correct org-type URL. |
| Microsoft provisions successfully, but every MCP call returns **404** | This is a different failure from Salesforce's server-definition error. | Check whether the Teams OAuth registration was restricted to **Existing Teams app**. Microsoft's MCP guidance says to use **Any Teams app**. Also confirm endpoint/registration consistency. |
| Cowork says **“Authentication is still processing. Please try again.”** | Authentication has not completed for the requested tool; the message alone does not distinguish Salesforce, Microsoft configuration, or stale plugin state. | Check which plugin is actually requesting sign-in, compare registration IDs/endpoints, allow documented propagation, and use the independent Salesforce checkpoint. Do not keep creating duplicate apps without isolating the layer. |
| An old Salesforce plugin requests authentication instead of the new one | An enabled obsolete plugin can interfere with task startup. | With approval, disable only the obsolete Cowork plugin, then retry using the new one. Preserve unrelated integrations. |
| Redirect/callback mismatch | The OAuth request and registered callback differ. | Register the exact Microsoft callback, including `oAuthRedirect` capitalization. Localhost and Postman callbacks do not replace it. |
| Token exchange fails after authorization | The sign-in succeeded but token redemption did not. | Recheck Consumer Key/Secret pairing, My Domain authorization/token hosts, callback, PKCE, and request-body authentication. Start a fresh authorization attempt rather than reusing an authorization code. |
| Login targets the wrong Salesforce org | The browser session or OAuth host is not the intended org. | Use the intended My Domain and verify the returned user/org context. Keep Starter, Developer, and production registrations distinctly named. |
| Tool rejects an argument such as `query` | The call does not match the live tool schema. | Inspect `tools/list`. This lab's `soqlQuery` accepted **`q`**. |
| Count appears as `13.0`, or `totalSize` is `1` | Aggregate numeric formatting and row count are being confused. | Read the aggregate alias (`accountCount` here). Accept valid integral numeric representations; do not interpret the number of aggregate rows as the Account count. |
| Results are incomplete or differ by user | Sharing, field/object permissions, pagination, or changes during the query may affect results. | Check effective Salesforce permissions, retrieve all pages, deduplicate by Id, and reconcile counts from the same user/context. |
| Works initially, fails later | Initial sign-in did not validate the entire refresh/revocation lifecycle. | Check refresh-token scope/policies, rotation, expiry, current credentials, and revocation. Test reconnection under the actual customer policy. |
| Cowork or the connector is not visible | Licensing, feature availability, tenant choice, assignment, or propagation may be involved. | Check the intended tenant, supported role/license, Cowork enablement, selected-user rollout, and propagation before editing Salesforce. |

**Why the first lab failed:** The initial environment was Starter. It issued tokens with `mcp_api`, but the hosted MCP endpoint rejected them with 401. Starter's published API limitation made it unsuitable for this walkthrough. Moving to an API-enabled Developer org, enabling JWT-based named-user tokens, and activating SObject Reads produced successful calls. This sequence supports the prerequisites above; it does **not** prove that every 401 is a license failure.

## 12. Before moving beyond the lab

- **Rotate exposed lab credentials.** If a secret appeared in chat, a recording, or an unredacted screenshot, treat it as exposed. Coordinate replacement in Salesforce and Microsoft's OAuth registration, then reauthorize/retest as required.
- **Remove temporary callbacks** such as localhost/Postman when no longer needed, with change approval. Keep the Microsoft callback while the integration is in use.
- **Use least privilege on both sides.** Replace broad lab administrative access with approved Salesforce user permissions and a controlled ECA authorization policy. Expand Microsoft rollout only after pilot review.
- **Review secret enforcement and token policies** with both vendors' current guidance. Test expiry, refresh-token rotation, revocation, and user offboarding; do not weaken support-controlled requirements.
- **Keep the endpoint read-only.** This proof does not authorize or validate write-capable tools.
- **Review data handling and output access.** Salesforce results and derived PowerPoints can contain sensitive data. Apply your organization's OneDrive sharing, retention, sensitivity-label, and access policies.
- **Monitor consumption and failures.** Confirm Salesforce Flex Credit implications, applicable API/service limits, and available audit/usage records.
- **Retire obsolete configurations deliberately.** Disabling a Cowork plugin is not the same as deleting a Microsoft OAuth registration or revoking a Salesforce grant. Record ownership/dependencies before removing anything.

The completed lab proves **initial read-only retrieval and presentation creation**, not production readiness, uninterrupted long-term refresh, or write access.

## References

Vendor guidance consulted for this walkthrough:

| Topic | Primary source |
| --- | --- |
| Hosted MCP capabilities and Flex Credits | [Salesforce Hosted MCP Servers overview](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html) |
| External Client App, scopes, JWTs, hardening | [Create an External Client App](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) |
| Edition/API access, activation, URL variants | [Server Connection Failures](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/connection-issues.html) |
| Read-only tool reference | [SObject Reads](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/references/reference/sobject-reads.html) |
| Independent MCP client test | [Configure Postman](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/postman.html) |
| Starter/Pro API comparison | [Salesforce small-business pricing](https://www.salesforce.com/small-business/pricing/) |
| Developer lab signup | [Salesforce Developer Edition](https://www.salesforce.com/products/free-trial/developer/) |
| Custom federated connector and rollout | [Set up custom federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors) |
| Callback, registration fields, PKCE, app restriction | [Configure OAuth 2.0 authentication](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication-oauth) |
| Microsoft authentication troubleshooting | [Troubleshoot plugin authentication](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication-troubleshooting) |
| Microsoft licensing | [Microsoft 365 Copilot licensing](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-licensing) |

This is a reproducible customer lab guide, not a licensing determination, vendor support commitment, or production approval. Recheck the primary sources and your contracts before deployment.
