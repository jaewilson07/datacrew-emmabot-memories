---
description: Cards API POST /v1/cards/chart returns undocumented 500 errors for stale dataSetId, missing columns, or deleted Beast Mode references.
---

# Cards API: 500 Error on Invalid References

## The Gap

The OpenAPI spec for **Create Chart Card** (`POST /v1/cards/chart`) documents only three responses:

| Status | Description |
|--------|-------------|
| `200` | OK — returns `CardDefinition` |
| `403` | Forbidden |
| `409` | Conflict |

**500 Internal Server Error** is a common failure mode but is **not documented** as a possible response. Users receive a bare 500 with no error body explaining what went wrong.

## When It Happens

500 errors on `POST /v1/cards/chart` are most commonly caused by:

1. **Stale/invalid `dataSetId`** — the `dataSetId` in the request body references a dataset that has been deleted or no longer exists in the instance.
2. **Missing column references** — `chartBody.columns`, `groupBy`, `orderBy`, or `filters` reference column names that don't exist in the target dataset.
3. **Beast Mode formulas pointing to deleted datasets** — calculated fields or formulas in the card definition reference datasets that have been removed.

## Why It's Hard to Debug

- The 500 response body contains no descriptive error message (unlike the `400` responses on other Domo API endpoints, which include `statusReason` and `message` fields).
- There is no way to distinguish between "dataset not found" and "column not found" from the response alone.
- The error is opaque: you must inspect the request body field-by-field to find the invalid reference.

## Workaround / Debugging Steps

When you hit a 500 on card creation:

1. **Verify the `dataSetId` exists** — `GET /v1/datasets/{dataSetId}` (the Platform API returns the dataset with a `deleted: true` flag if it's been removed, rather than a 404).
2. **Check column names** — `GET /api/data/v3/datasources/{dataSetId}` to list the actual column names. Compare against `chartBody.columns`, `groupBy`, `orderBy`, and `filters`.
3. **Check Beast Mode references** — if the card definition includes calculated fields or formulas, verify that all referenced datasets still exist.
4. **Try a minimal body** — create the card with only `dataSetId` and a single column to isolate which field is causing the failure.

## What the Docs Should Say

- Document `500` as a possible response for `POST /v1/cards/chart`.
- Explain the common causes (stale `dataSetId`, missing columns, deleted Beast Mode references).
- Ideally, the API should return `400` or `422` with a descriptive error body for invalid references, rather than a bare `500`.

## Sources

- OpenAPI spec: [Create Chart Card](https://www.domo.com/docs/portal/5bba626873010-create-chart-card)
- Community confirmation: [DUG Forum — How to create a card via the DOMO Card API](https://community-forums.domo.com/main/discussion/69037/how-to-create-a-card-via-the-domo-card-api) (users reporting 500 with no error details)
- Flagged by bvk in DUG Slack #C012281U58F (Nov 23, 2026)