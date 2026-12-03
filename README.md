# Idira REST IO

Ingest platform-wide audit events from the **Idira Audit Service** (formerly CyberArk Identity
Security Platform) into Cribl Stream via the documented SIEM Integration API.

Ships one REST collector, its breaker ruleset, and a route + pipeline that strips fields whose
**value** is null or empty. **No event and no unmapped field is ever discarded.**

> **Product naming.** Idira = CyberArk. Hostnames (`*.cyberark.cloud`), header keys
> (`x-cybr-telemetry`, `x-api-key`), API paths (`/api/audits/stream/…`), scopes
> (`isp.audit.events:read`), the `aud=cyberark.isp.audit` claim, response field names, and the
> role name **Read Only System Administration** all stayed on the legacy names — do not rebrand
> them to `idira`.

---

## ⚠️ Upgrading from 1.x

**2.0.0 removed the Identity Security Platform collector (`cyberark_identity_logs`).** Because
the Pack ID is unchanged, an upgrade applies **in place**: that job, its saved state, its
pipeline, and its route are deleted. Any Worker Group route of yours that filters on
`cyberark_identity_logs` will go quiet **without raising an error**. Export that collector
before upgrading if you still need it; it cannot be certified under the Audit Service kit.

---

## Scope and limits

- **Services:** Idira Identity Security Platform, Audit Service.
- **Events:** all platform-wide audit events, filtered only by time. Narrow further with the
  optional `Idira_Collection.application_code` Variable.

| Limit | Value |
|:--|:--|
| Call rate | Stream APIs callable **once a minute**. Default schedule is every 5 min |
| Page size | `results` returns pages of **500** |
| Retention | Previous **7 days only** — an outage longer than 7 days loses events permanently |
| SIEM slots per tenant | **Two.** This Pack consumes one |

---

## Setup in CyberArk / Idira

### 1. OAuth2 Server web app

**Identity Administration → Inventory → Targets → Applications → Add Web Apps → Custom** → add
**OAuth2 Server**.

| Tab | Setting |
|:--|:--|
| Settings | **Application ID** = `cribl_audit_app` (last path segment of the token URL) |
| Tokens | Token Type `jwtRS256`, enable **Client Creds** auth method |
| Scope | Add `isp.audit.events:read` |
| Advanced | Paste the claim script below |

```javascript
setClaim('tenant_id', TenantData.Get("CybrTenantID"));
setClaim('aud', 'cyberark.isp.audit');
```

> **Without the Advanced claim script the token is issued but rejected by the Audit Service
> (403 Forbidden on `createQuery`).**

Set **Allowed REST APIs** to the endpoints this Pack calls — not `.*`.

### 2. Service user

1. **Inventory → Identities → Users → Add User** — set **Status: is OAuth confidential client**.
   Note the full UPN (e.g. `svc_cribl_audit@cyberark.cloud.12345`); this UPN is the `client_id`.
2. **Unset `Password must be changed at next login`** and confirm the user is **not locked**.
   Both cause `400 access_denied / invalid client creds or client not allowed` — the same error
   as a wrong password. Log in once as the user in a private browser if in doubt.
3. **Users → Sets → All Service Users** → open user → **Application Settings** → add the OAuth2
   app.
4. Grant the user the **Read Only System Administration** role right — exactly as written.
   `Report Management` returns zero events with no error.
5. Back on the OAuth2 app → **Permissions** → add the user **directly** (not only via a role)
   with **Grant, View, Run, Automatically Deploy**. Save.

#### Verify auth before configuring Cribl

```bash
curl -X POST https://<identity_host>/oauth2/token/<app_id> \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<full_UPN>" \
  --data-urlencode "client_secret=<password>" \
  --data-urlencode "scope=isp.audit.events:read"
```

A healthy response has `access_token`. Any `400 access_denied` means the token endpoint reached
the app but CyberArk rejected the user — see **Troubleshooting**.

Reference: [Export audit activities to SIEM applications](https://docs.cyberark.com/setup/latest/en/content/setup-space/ecosystem-integration/integrate-siem-main.htm)

### 3. SIEM API key

An administrator with the **Show Export to SIEM in Administration space** right opens the
**Setup** space → **Integrations → Export to SIEM → Create → Create SIEM integration**.

- **Copy the API key immediately — it is shown once and cannot be re-displayed.**
- Copy the **API base URL** — this is your `audit_host`.
- The integration's name and description cannot be edited afterwards.

Reference: [Integrate Audit with third-party SIEM applications](https://docs.cyberark.com/setup/latest/en/content/siem-integration/siem-export-3rd-party.htm)

---

## Configure Cribl Stream

### Create two Secrets

**Worker Group Settings → Security → Secrets** (names unchanged from 1.x):

| Name | Type | Value |
|:--|:--|:--|
| `cyberark_api_key` | API Key and Secret Key | OAuth2 service user's Client ID + Client Secret |
| `cyberark_audit_x_api_key` | Text | SIEM integration API key (from **Setup** step 3) |

### Set the Pack Variables

**Knowledge → Variables.** All five ship with defaults; the collector reads from them — you never
hand-edit the collector form.

| Variable | Status | Keys |
|:--|:--|:--|
| `CyberArk_Hosts` | **Required** | `audit_host` (from the SIEM integration page); `identity_host` = `<tenant>.id.cyberark.cloud` — still required: the OAuth token is minted here |
| `Idira_OAuth` | **Required** | `app_id` = `cribl_audit_app` (must match the OAuth2 app exactly, or the token request 404s); `scope` = `isp.audit.events:read` |
| `Idira_Telemetry` | **Required** | `integration_name`, `integration_version` (must match Pack version `2.0.2`), `vendor_name`. `it` is fixed at `SIEM`. Never use `&` or `=` in `integration_name` or `vendor_name` |
| `Idira_Secrets` | Only if you rename | `api_key` → `cyberark_api_key`, `siem_api_key` → `cyberark_audit_x_api_key` |
| `Idira_Collection` | Optional | `page_size` (500 is the API max); `application_code` — empty = all services, or e.g. `["DPA"]` to cut volume server-side |

Leave **Capture headers** at `false` — it writes the bearer token and API key into event payloads.

---

## ⚠️ After importing from a `.crbl` export

**Skip this section if you installed from the Git repo** — the repo carries the real header
expressions. It only applies when importing an **exported `.crbl` artifact** or re-importing a
Pack you've exported in the UI.

Cribl's exporter scrubs `*RequestHeaders[].value`, `username`, `password`, and
`clientSecretParamValue` to `changeme`. This is deliberate (prevents credentials leaking into
distributed Packs) and not configurable. URLs, request bodies, and request params survive —
which is why the OAuth2 credential lives in `loginBody` (preserved) rather than an
`Authorization: Basic` header (scrubbed).

Five fields, **only two distinct values** to re-paste:

**Value 1 — SIEM API key** (into `x-api-key` on Discover and Collect):

```javascript
`${C.Secret(C.vars['Idira_Secrets'].siem_api_key, 'text').value}`
```

**Value 2 — telemetry** (into `x-cybr-telemetry` on Discover, Collect, and Authentication):

```javascript
`${C.Encode.base64(`in=${C.vars['Idira_Telemetry'].integration_name}&it=SIEM&iv=${C.vars['Idira_Telemetry'].integration_version}&vn=${C.vars['Idira_Telemetry'].vendor_name}`).replace(/\+/g,'-').replace(/\//g,'_')}`
```

| # | Where | Field | Paste |
|:--|:--|:--|:--|
| 1 | Discover | `x-api-key` | Value 1 |
| 2 | Discover | `x-cybr-telemetry` | Value 2 |
| 3 | Collect | `x-api-key` | Value 1 |
| 4 | Collect | `x-cybr-telemetry` | Value 2 |
| 5 | Authentication | `x-cybr-telemetry` | Value 2 |
| — | Authentication | `username`, `password` | leave `changeme` — unused |

**Verify the decoded telemetry header before go-live.** With the shipped defaults:

```
plaintext : in=Cribl Stream Security Analytics&it=SIEM&iv=2.0.2&vn=Cribl, Inc.
encoded   : aW49Q3JpYmwgU3RyZWFtIFNlY3VyaXR5IEFuYWx5dGljcyZpdD1TSUVNJml2PTIuMC4yJnZuPUNyaWJsLCBJbmMu
```

> **Maintainers:** the Git source carries the real expressions. If you re-export a `.crbl` from
> Stream and re-commit, expect these five values to flip back to `changeme` — restore them from
> the pre-export diff before pushing.

---

## Run and verify

1. Configure your Destination(s).
2. Review the route and pipeline, transform or enrich as desired.
3. Enable **Scheduling** on the collector.

Time filters are pre-configured: the collector ships `earliest: -6m`, `latest: -1m`, schedule
`*/5`, and full State Tracking. State drives `dateFrom` once the first run completes — the
`earliest/latest` values only matter on first run and for manual replays.

### Verify pagination on your first run

Pick a window with >500 events, run with explicit Earliest/Latest, and count
`/api/audits/stream/results` calls in the Task logs.

- **Expected:** more than one `results` call, total events above 500.
- **If you see exactly one call and exactly 500 events:** `pagination.attribute` is the dotted
  path `paging.cursor.cursorRef` instead of the leaf `cursorRef`. See **Pagination** below.

---

## Pagination

`results` responds with `{ "data": [...], "paging": { "cursor": { "cursorRef": "..." } } }`.

```yaml
pagination:
  type: response_body
  attribute:
    - cursorRef          # the leaf key — NOT paging.cursor.cursorRef
  maxPages: 0            # 0 = all pages
  lastPageExpr: ""       # termination via stopOnEmptyResults
```

> **`cursorRef`, not `paging.cursor.cursorRef`.** Cribl's engine binds on the leaf key, not the
> dotted path. The dotted path makes `${cursorRef}` in `collectBody` fail to bind and the job
> stops after one 500-event page per run. Verified against a live tenant 2026-12-01 (CyberArk
> Support case 00037281).
>
> `sortModel` in the Discover body is ignored by the Audit Service — cosmetic.

---

## Deduplication

`uuid` is the stable event identifier. The pack applies two in-stream layers:

1. **Query-level** — State Tracking advances `dateFrom` to `state.latestTime + .001` so a given
   event is requested in exactly one cycle.
2. **Pipeline-level** — a Suppress function keyed on `uuid` (15-min window) catches intra-run
   cursor replay.

> **Expect residual duplicates — dedup at the destination on `uuid`.** Suppress keeps state
> **in memory per worker process**, and each scheduled collection run spawns a fresh task, so
> the cache does not carry across runs or across workers. Combined with the API's inclusive
> `dateFrom`, cursor replay, and HTTP retry behavior, some events will arrive 2–3 times. Final
> deduplication is the integrator's responsibility per the Idira SIEM dev guide:
>
> - **Splunk** — search-time `| dedup uuid`, or an index-time `TRANSFORMS` on the `uuid` field
> - **Elastic / OpenSearch** — set `_id` to `uuid` on ingest so exact duplicates overwrite
> - **Cribl Lake / Search** — dedup at query time, or compact in a scheduled job on `uuid`
> - **Other destinations** — any unique-key enforcement on `uuid` will do

---

## Field mapping

The request uses **snake_case**, the response uses **camelCase** (e.g. request
`application_code` → response `applicationCode`).

| Response field | Notes |
|:--|:--|
| `uuid` | Stable event identifier. Used for dedup |
| `timestamp` | Unix epoch in **milliseconds**. The breaker auto-detects the unit. Preserved in UTC |
| `tenantId`, `applicationCode`, `serviceName`, `component`, `auditCode`, `auditType`, `actionType`, `action`, `username`, `userId`, `source`, `message`, `customData`, `target`, `targetAccount`, `targetPlatform`, `safe`, `sessionId`, `accountId`, `accountName`, `accessMethod`, `identityType`, `correlationId`, `command`, `cloudProvider`, `cloudAssets`, `cloudIdentities`, `cloudWorkspacesAndRoles` | Present on every event; frequently `null` |

Verified against the shipped sample:

- **Never returned despite being requested:** `arrival_timestamp`, `checksum`, `cloud_roles`,
  `cloud_workspaces`, `vaulted_accounts`.
- **Returned without being requested:** `isDr`, `originRegion`. Passed through, not dropped.

See [Audit events and codes](https://docs.cyberark.com/audit-and-reports/latest/en/content/audit/product-audits/audit_events_and_codes.htm) for the per-service `auditCode` reference.

---

## Troubleshooting

| Symptom | Cause | Fix |
|:--|:--|:--|
| `400 access_denied / invalid client creds or client not allowed` | Service user locked, password change required, missing Run permission, scope not registered on the app, wrong `client_id` format (short name instead of full UPN), or special chars in password corrupted by shell `-d` | Walk through the Step 2 curl checks. Lockout silently reports the same message as a wrong password |
| `400 Bad Request / Bad request syntax` on `createQuery` | Discover body missing a time filter — no `earliest` and no state-tracking `latestTime` yet | Set **Earliest** (e.g. `-1h`) in the Run panel for the first run; state tracking takes over afterwards |
| `403 Forbidden` on `createQuery` | Missing Advanced-tab claim script on the OAuth2 app; mismatched SIEM API key vs `audit_host`; or scrubbed `x-api-key`/`x-cybr-telemetry` headers after a `.crbl` import | Confirm the claim script (Step 1), re-copy the SIEM API key, and re-paste the 5 header values from **After importing from a `.crbl` export** |
| Token succeeds, zero events, no error | Service user missing **Read Only System Administration** (probably has `Report Management`) | Add the correct role, save |
| Collection caps at 500 per run | `pagination.attribute` is `paging.cursor.cursorRef` | Change to `- cursorRef` |
| Scheduled runs re-collect the same window (duplicate events) | `dateFrom` expression using `earliest || state.latestTime+.001` — `earliest` wins on every scheduled run and state is bypassed | Use `state.latestTime ? (state.latestTime+.001).toPrecision(13) : earliest`. The Suppress function on `uuid` catches intra-run residuals |
| 2–3 duplicate `uuid`s arriving at the destination | Suppress state is per-worker-process; cross-run cursor replay / inclusive `dateFrom` / retry dups slip through | Expected residual. Dedup at the destination on `uuid` — see **Deduplication** |

---

## Release notes

### 2.0.2 — 2026-12-02
- **Fixed state tracking.** `dateFrom` now uses `state.latestTime` when it exists and falls back
  to `earliest` only on first run. Previously `earliest || state.latestTime+.001` meant
  `earliest` always won on scheduled runs, so each run re-pulled the full relative window.
- **Added Suppress function on `uuid`** in the parsing pipeline (15-minute window) — catches
  intra-run cursor replay and inclusive-boundary `dateFrom` collisions. Destination-side dedup
  still required for cross-run / cross-worker residuals.
- Default schedule tuned: `cronSchedule: */5`, `earliest: -6m`, `latest: -1m`.
- `disableTimeFilter: true` — Cribl's post-filter is now off; the state-driven `dateFrom` in
  the Discover body is the authoritative time boundary.
- Git source now carries real header expressions. Importing from a `.crbl` export still needs
  the 5-paste step; importing from the repo does not.
- Sample set replaced with a current `idira_audit.log` capture (10 events, scrubbed).

### 2.0.1 — 2026-12-01
- **Fixed pagination attribute** — `cursorRef` (was `paging.cursor.cursorRef`, which silently
  capped at one 500-event page per run). Verified live (CyberArk Support case 00037281).
- Added Troubleshooting section and a pre-Cribl curl sanity check in Step 2.
- Service-user setup now calls out the OAuth confidential client flag, must-change-password
  trap, lockout check, and full-UPN `client_id` format.

### 2.0.0 — 2026-11-19
**Breaking:** removed the Identity Security Platform collector (`/Redrock/query` is an Idira
Identity API, not an Audit Service endpoint). Saved state for that job is discarded on upgrade.
**Added:** `x-cybr-telemetry` header on all three call sites, cursor pagination, three new Pack
Variables (`Idira_Secrets`, `Idira_OAuth`, `Idira_Collection`), field mapping reference, scope
and limits documentation, *After you import the Pack* section.
**Changed:** token request moved from `authentication: oauth` to `authentication: login` so the
OAuth2 client credentials survive export (post-import entry: 7 fields / 4 values → 5 fields /
2 values). Same `client_credentials` grant, same `.id.` endpoint.
**Fixed:** README role right (`Report Management` → **Read Only System Administration**),
`Allowed REST APIs = .*` → restrict to endpoints called, added OAuth2 app token type /
Client Creds / Advanced claim script.
**Unchanged (backward compatibility):** Pack ID, job ID `cyberark_audit_logs`, pipeline
`cyberark_audit_parsing`, breaker ruleset `CyberArk_API_Ruleset`, `CyberArk_Hosts` Variable,
Secret names.

### 1.0.0 — 2026-02-09
Initial release.

---

## Contributing / Contact

Connect with Kelsey Prior (<kprior@cribl.io>) or Randy Corelli (<rcorelli@cribl.io>) on
[Cribl Community Slack](https://cribl-community.slack.com).

## License

[Apache 2.0](https://github.com/criblio/appscope/blob/master/LICENSE)
