# CryolithOS API Reference

**Last updated**: 2024-11-03 (before the quota_api.pro rewrite — if something's wrong, check CRYOLITH-441)

**Base URL**: `https://api.cryolith.io/v2`

**Auth**: Bearer token in header. `Authorization: Bearer <token>`. Token from `/auth/exchange`. See Rodrigo's onboarding doc if you can't find where tokens come from.

---

> ⚠️ **NOTE**: This doc covers v2. The v1 endpoints are still live but Fatima is supposed to be killing them end of Q1 (she hasn't). Don't use `/v1/concession/*` for anything new. I mean it.

---

## Authentication

### POST /auth/exchange

Exchange an org API key for a short-lived session token (90 min TTL, used to be 60 but Dmitri complained).

**Request**

```json
{
  "api_key": "your_org_key",
  "org_id": "string"
}
```

**Response**

```json
{
  "token": "string",
  "expires_at": "ISO8601",
  "scope": ["concessions:read", "concessions:write", "quota:read"]
}
```

**Notes**: `scope` is set at org level. If you're missing `quota:write` it's because Yannick didn't provision it. Open a ticket. Scope changes take ~15 min to propagate (cache thing, TODO: fix before v3).

---

## Concessions

### GET /concessions

List all concessions the authenticated org has access to. Paginated.

**Query params**:
- `page` — default 1
- `per_page` — default 50, max 200 (we had it at 500 but it was destroying the DB, long story, see CRYOLITH-288)
- `status` — `active | suspended | revoked | pending_review`
- `basin` — filter by brine basin ID (e.g. `atacama_salar_norte`)
- `treaty_zone` — `A | B | C | D` per the 2019 zone delineation. Zone D is barely implemented, don't rely on it

**Response**

```json
{
  "data": [
    {
      "concession_id": "string",
      "name": "string",
      "basin_id": "string",
      "treaty_zone": "A",
      "status": "active",
      "extraction_limit_m3_day": 14200,
      "current_usage_pct": 73.4,
      "valid_from": "2022-01-01",
      "valid_until": "2029-12-31",
      "holder_org_id": "string"
    }
  ],
  "meta": {
    "total": 142,
    "page": 1,
    "per_page": 50
  }
}
```

---

### GET /concessions/:id

Get single concession by ID. Pretty straightforward.

**Response**: same shape as one item from the list above, plus an `attachments` array with document refs (permits, environmental assessments, etc). The `attachments` field was added in November and is not backfilled for concessions created before 2023-06-01. I know. It's on the list.

---

### POST /concessions

Create a new concession record. This does NOT automatically file with the DGA — that's still a manual step. We wanted to automate it but the DGA's portal doesn't have an API. Classic.

**Body**:

```json
{
  "name": "string",
  "basin_id": "string",
  "treaty_zone": "string",
  "extraction_limit_m3_day": 0,
  "valid_from": "date",
  "valid_until": "date",
  "coordinates": {
    "lat": -23.12,
    "lon": -68.44
  },
  "notes": "string (optional)"
}
```

`extraction_limit_m3_day` must not exceed the basin's remaining allocable quota. We validate this server-side. If you get a 422 with `BASIN_QUOTA_EXCEEDED` and you're sure you're under limit, it's probably the cache again. Wait 10 min or hit `/admin/quota/flush` if you have access (most orgs don't).

**Returns**: the created concession object + `201`.

---

### PATCH /concessions/:id

Partial update. Only `notes`, `name`, and `status` are patchable after creation. Changing `extraction_limit_m3_day` requires going through the quota amendment flow (see Quota section). Don't try to patch it directly, it silently ignores the field and doesn't tell you — TODO: make it return a 400 for this, it's confusing everyone (CRYOLITH-502)

---

### DELETE /concessions/:id

Soft delete only. Sets status to `revoked`. There is no hard delete. There will never be a hard delete. Per treaty obligations, records must be retained 25 years. Ask legal if you don't believe me.

---

## Quota Management

> ⚠️ This whole section is pre-rewrite. The `quota_api.pro` module changed a bunch of this behavior. I'll update when I have time. The endpoint paths are the same but some response fields changed — specifically `allocated_remaining` was renamed to `remaining_allocable` somewhere around October. Both might be present depending on which pod you hit. Yes really. Henrique is fixing the rollout.

### GET /quota/basins

List all brine basins with current quota status.

**Response**:

```json
{
  "basins": [
    {
      "basin_id": "atacama_salar_norte",
      "display_name": "Salar del Norte",
      "total_quota_m3_day": 380000,
      "allocated_m3_day": 291400,
      "remaining_allocable": 88600,
      "treaty_zone": "A",
      "sustainability_index": 0.61,
      "last_audit_date": "2024-08-14"
    }
  ]
}
```

`sustainability_index` is between 0 and 1. Below 0.45 triggers a review. Below 0.30 triggers a freeze. The thresholds are hardcoded in the quota service config. I asked Tomás if we could make them configurable and he said maybe in v3.

---

### GET /quota/basins/:basin_id/history

Returns daily quota usage history for a basin. Defaults to last 90 days. Max 365 days. Data before 2022-03-01 is sparse because that's when we started collecting it properly (before that was all manual spreadsheets from Claudia's team — not in the system).

**Query params**:
- `from` — ISO date
- `to` — ISO date
- `resolution` — `daily | weekly | monthly` (default daily)

---

### POST /quota/amendments

Request a quota amendment for an existing concession. Goes into a review queue. Approval typically takes 3-10 business days, longer during the annual review window (December, basically nothing gets processed).

**Body**:

```json
{
  "concession_id": "string",
  "requested_limit_m3_day": 18000,
  "justification": "string",
  "supporting_doc_ids": ["string"]
}
```

`supporting_doc_ids` reference documents uploaded via `/documents`. Amendments without supporting docs will sit in queue forever. I'm not exaggerating.

**Response**:

```json
{
  "amendment_id": "string",
  "status": "pending_review",
  "submitted_at": "ISO8601",
  "estimated_review_by": "ISO8601 (rough estimate, don't put it in a contract)"
}
```

---

### GET /quota/amendments/:id

Check amendment status. `status` field is one of: `pending_review | under_review | approved | rejected | withdrawn`.

---

## Documents

### POST /documents

Upload a supporting document (PDF, TIFF, or shapefile zip — yes shapefiles, for the coordinate boundary stuff). Max 50MB. We had it at 20MB but every Chilean environmental assessment we've ever seen is 35MB of scanned faxes.

**Content-Type**: `multipart/form-data`

**Fields**:
- `file` — the file
- `doc_type` — `permit | environmental_assessment | water_rights_cert | other`
- `concession_id` — optional, links doc to concession on upload

**Response**:

```json
{
  "document_id": "string",
  "filename": "string",
  "size_bytes": 0,
  "uploaded_at": "ISO8601",
  "status": "processing | ready | failed"
}
```

Status goes `processing → ready` usually in under 30 seconds. If it's stuck in `processing` for more than 5 minutes, something's wrong with the OCR worker. Ping ops.

---

### GET /documents/:id

Fetch document metadata. Add `?download=true` to get a presigned S3 URL valid for 15 minutes.

---

## Monitoring & Alerts

### GET /monitoring/extractions

Real-time (ish, 15-min lag from field sensors) extraction readings per concession.

**Query params**:
- `concession_id` — required
- `from` / `to` — ISO datetime (not just date, this is timestamps)

**Response**:

```json
{
  "readings": [
    {
      "timestamp": "ISO8601",
      "flow_rate_m3_h": 142.7,
      "daily_cumulative_m3": 1980.4,
      "sensor_id": "string",
      "signal_quality": "good | degraded | offline"
    }
  ]
}
```

`signal_quality: offline` means we haven't heard from the sensor in 45+ minutes. Could be a comms issue, could be the sensor's dead, could be someone unplugged it (it happens). Don't raise an incident until it's been offline 3+ hours — the Atacama RF situation is what it is.

---

### POST /monitoring/alerts

Create an alert rule for a concession.

**Body**:

```json
{
  "concession_id": "string",
  "alert_type": "threshold_pct | daily_limit_approach | sensor_offline",
  "threshold": 85,
  "notify_emails": ["string"],
  "webhook_url": "string (optional)"
}
```

`threshold` is a percentage of the concession's extraction limit. So `85` means "alert when we hit 85% of our daily allowed extraction." The `daily_limit_approach` type ignores `threshold` and fires at 90% fixed — we should make that configurable but it hasn't come up enough for anyone to actually file the ticket.

---

## Errors

Standard HTTP status codes. Error body:

```json
{
  "error": "ERROR_CODE_STRING",
  "message": "human readable",
  "request_id": "for support tickets"
}
```

Common codes:
- `BASIN_QUOTA_EXCEEDED` — you've hit the allocable limit for the basin
- `CONCESSION_NOT_FOUND` — check your ID, also check you have access to that org's concessions
- `TREATY_ZONE_RESTRICTION` — action blocked due to zone-level restriction (usually Zone D)
- `AMENDMENT_IN_PROGRESS` — can't submit another amendment while one is pending
- `DOCUMENT_PROCESSING` — document not yet ready, try again
- `RATE_LIMITED` — you're at 1000 req/min. If you actually need more than that, talk to us

---

## Rate Limits

1000 requests/minute per org token. Monitoring endpoints are exempt (we don't want people throttling their sensor polling). Headers:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1730000000
```

---

## Changelog (abbreviated, for context)

- **2024-11-03** — this doc. mejor que nada
- **2024-10-xx** — quota_api.pro rollout started, Henrique's problem now
- **2024-09-15** — Zone D endpoints added, mostly broken
- **2024-07-01** — `/monitoring/alerts` webhooks added (CR-2291)
- **2024-03-28** — per_page cap lowered to 200 (CRYOLITH-288)
- **2023-11-??** — v2 launch, I don't remember exactly when

---

*Questions: find me on Slack or bother Rodrigo. Don't email the generic api-support@ address, nobody checks it. Seriously.*