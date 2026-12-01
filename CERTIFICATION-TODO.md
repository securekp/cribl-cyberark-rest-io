# Idira Certification — Remaining Work

**Target kit:** `audit-service/siem-integration` (cyberark/idira-partner-integration-docs)
**Telemetry `it` value:** `SIEM` (fixed by Idira registry)
**Current Pack version:** 2.0.1
**Last updated:** 2026-12-01

Full migration history and the Pack-exporter scrubbing analysis lived in `IDIRA-MIGRATION-PLAN.md`
through the 2.0.0 release and have been retired now that the engineering work is complete. This
file tracks only what still has to happen before submission.

---

## Engineering — done

Shipped in the working tree as **2.0.1**. The migration itself is finished:

- Identity collector, pipeline, route, breaker rules and samples deleted — only documented Audit
  Service endpoints remain.
- `x-cybr-telemetry` header wired to the `Idira_Telemetry` Variable on token, discover and collect
  calls.
- Cursor pagination verified against a live tenant 2026-12-01 (`attribute: [cursorRef]`, CyberArk
  Support case 00037281). `sortModel` ignored by the Audit Service — cosmetic.
- OAuth2 token request moved from `authentication: oauth` to `authentication: login` so the OAuth2
  client ID and secret survive Pack export. Verified live against the tenant 2026-12-01.
- Five new Pack Variables cover every configurable field; the collector reads from them rather
  than carrying hand-edited JS.
- README rewritten with the correct role right (`Read Only System Administration`), the Advanced-
  tab claim script, OAuth2 app configuration, service-user Status flag, lockout/must-change-
  password troubleshooting, scope-of-collection statement, 7-day retention, two-SIEM-slot
  disclosure, and a field-mapping reference.
- `package.json` → `displayName` "Idira REST IO", `idira`/`siem` streamtags added, `cyberark` kept
  for backward compatibility.
- `default/pack.yml` logo swapped to the Cribl 400×400 PNG, 2026-12-01.

---

## Outstanding before submission

| Blocked on | Item |
|:--|:--|
| **Idira Technical Alliances** | Agree the `integration_name` and `vendor_name` values in `Idira_Telemetry`. The shipped defaults are placeholders; the agreed values decode into the `x-cybr-telemetry` header on every API call |
| **Your call** | Decide the collection scope: Idira Identity Security Platform events only, or include Idira Privileged Access Manager SaaS. The second scope requires validating credential-retrieval and session-initiation events against a live PAM SaaS tenant |
| **Live tenant** | Functional validation on real events, including the stop / generate / restart interruption test (must produce no gap and no duplicates) |
| **Process** | Named production or pilot customer, security scan, 2–5 minute demonstration video (or live walkthrough), and signed attestation (partner name, integration name, version, date, contact) |
| **Optional** | Mask function over `customData`/`message`/`command` so credential values in a Fetch credential event's context are not re-emitted; document the 401/403 handling path alongside the existing `retryRules` 429/503 behavior |

## Marketplace listing (stage 5, after certification)

Fixed values from `marketplace-standards.md` — enforced at review:

- **Bucket:** Security Analytics (SIEM Integration)
- **Title format:** `<Vendor name> <Vendor product> <Use Case/solution>`
- **Idira Solution:** `Security Information & Event Management Integration`
- **Idira Products:** `Idira Identity Security Platform, Audit Service`
- **Overview:** exactly three headings — Business Problem, Solution, Key Features
- **Documentation asset:** named `Configuration guide` (sentence case), supplied as an HTML link
- **Submission:** email `cybr-bizdevtech@paloaltonetworks.com` with the tracking reference in the
  subject. No upload portal.

## Open naming rules (do not "fix" these)

From `naming-crosswalk.md` §3 — product names changed; the API surface did not. Leave these as
written in the Pack and docs:

- `*.audit.cyberark.cloud` and `*.id.cyberark.cloud` hostnames
- `docs.cyberark.com` documentation links
- `x-cybr-telemetry`, `x-api-key`, `Authorization` header keys
- API paths `/api/audits/stream/createQuery`, `/api/audits/stream/results`, `/oauth2/token/<app-id>`
- Scope `isp.audit.events:read`; claim `aud=cyberark.isp.audit`
- Role name **Read Only System Administration** — character for character
- Response field names (`applicationCode`, `auditCode`, `customData`, …)

Nothing in this Pack is Idira-approved until the attestation is signed. Certification is a human
review.
