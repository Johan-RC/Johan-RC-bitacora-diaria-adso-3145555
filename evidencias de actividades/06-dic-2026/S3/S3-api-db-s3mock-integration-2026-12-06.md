# S3 API to database to S3Mock — local verification

**Date:** 6 December 2026 (after the 4 December freeze).
**Environment:** isolated test compose; local API at 127.0.0.1:18080, disposable PostgreSQL, and S3Mock. Synthetic values and data were used; ignored .env, PEM files, device_identity.json, and real credentials were not used.

## Observed result

- API Actuator: UP; db and ping components: UP.
- Fresh database: 95 Liquibase changesets applied; all 38 selected schema contracts passed (100% of those contracts, not line coverage).
- The API accepted a synthetic event through POST /api/v1/telemetry/events and returned one acknowledged ID.
- POST /api/v1/telemetry/events/{id}/evidence returned HTTP 201 for a synthetic 658-byte JPEG.
- Database query for the synthetic event UUID: events=1;evidence=1.
- The object was downloaded from S3Mock using the S3 API; its SHA-256 matched the previous read: 18a3d6e671f33be59fd2828812d2633ca6dcc881d6b7f823487bc13fe2b62d6a.
- Output records: api-health-2026-12-06.json, db-event-evidence-count-2026-12-06.txt, and s3mock-readback-hash-2026-12-06.json.

## Scope limit

The synthetic device was activated as a fixture directly in the disposable database; the test therefore does not prove the normal device claim/registration flow or authorization controls. Telemetry was posted directly to the API: this does not prove every UI flow, authenticated admin/user sessions, evidence visibility in the portal, deployed SeaweedFS, backup/restore, or a complete start with every client.

**Status:** additional technical evidence for API → DB persistence → S3Mock storage. S3Mock is a local substitute, not the production provider. This run occurred after the cutoff and is not counted as work completed before 4 December.

## AI use statement

OpenAI Codex assisted with the isolated test and report on 6 December 2026. Logs use synthetic data and contain no secrets or personal data.
