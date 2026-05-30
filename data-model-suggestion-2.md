# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Research Data Management · Created: 2026-05-25

## Philosophy

This model treats every state change as an immutable event in an append-only event store. The event store is the single source of truth; all queryable read models (datasets, metadata, access control, FAIR scores) are materialised projections rebuilt from the event stream. This is the CQRS (Command Query Responsibility Segregation) pattern applied to research data management.

The approach is a natural fit for RDM because research data provenance is itself a temporal narrative: a dataset is created, metadata is added, files are uploaded, access is granted, a FAIR assessment is run, the dataset is embargoed, published, cited, versioned, and eventually archived. Every one of these transitions is meaningful and must be auditable. PREMIS preservation metadata is fundamentally event-centric (the PREMIS Event entity records "what happened, when, and by whom"), and the OAIS reference model describes information packages flowing through submission, archival, and dissemination stages. An event-sourced design captures this provenance as a first-class architectural property rather than bolting audit logs onto mutable tables.

Real-world systems that use event sourcing for similar requirements include financial ledgers (every transaction is an immutable record), version control systems like Git (commits are immutable snapshots), and blockchain-based provenance systems. The key advantage for RDM is temporal querying: "what was the metadata of dataset X on the date it was published?" is trivially answered by replaying events up to that timestamp.

**Best for:** Platforms where full audit trails, regulatory compliance, temporal queries, and provenance chains are the primary architectural concern; teams comfortable with eventual consistency.

**Trade-offs:**
- (+) Complete, immutable audit trail by design -- every state change is preserved
- (+) Temporal queries ("show me the state at time T") are native operations
- (+) PREMIS event recording is inherent rather than bolted on
- (+) Dataset versioning is free -- each version is a sequence of events
- (+) Adding new event types requires no schema migration on the event store
- (-) Read model complexity: materialised views must be maintained and kept in sync
- (-) Eventual consistency: read models may lag behind the event store briefly
- (-) Higher storage requirements for event store + materialised read models
- (-) Querying requires either replay or pre-built projections; ad-hoc cross-entity queries are harder
- (-) Team must understand event sourcing patterns, which adds learning curve

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DataCite Metadata Schema 4.7 | DataCite properties are captured as `MetadataUpdated` events; the dataset read model materialises current DataCite-compliant metadata |
| PREMIS v3.0 | PREMIS events are a subset of the event store -- every preservation action is already an event with PREMIS-standard fields |
| ISO 14721 (OAIS) | SIP/AIP/DIP transitions are modeled as events: `PackageSubmitted`, `PackageArchived`, `PackageDisseminated` |
| OCFL v1.1 | OCFL version history aligns with event sequences; each `FileAdded`/`FileRemoved` event corresponds to an OCFL version |
| RDA DMP Common Standard | DMP lifecycle is an event stream: `DMPCreated`, `DMPSubmitted`, `DMPApproved` |
| Dublin Core / DCAT | Read model tables are projected to produce Dublin Core and DCAT-compliant exports |
| BagIt (RFC 8493) | BagIt packaging is triggered by `ExportRequested` events and recorded as `PackageCreated` events |
| ORCID / OAuth 2.0 | Identity events (`UserAuthenticated`, `OrcidLinked`) are part of the event stream |
| ISO 8601 | All event timestamps use `TIMESTAMPTZ`; EDTF strings are stored in event payloads |

---

## Event Store (Write Side)

```sql
-- The event store: single append-only table for all domain events
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,           -- aggregate root ID (dataset, DMP, user, etc.)
    stream_type     TEXT NOT NULL,            -- 'Dataset', 'DMP', 'User', 'Collection', 'Institution'
    event_type      TEXT NOT NULL,            -- 'DatasetCreated', 'MetadataUpdated', 'FileUploaded', etc.
    event_version   INTEGER NOT NULL,         -- sequence number within the stream
    payload         JSONB NOT NULL,           -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',  -- actor, IP, user-agent, correlation_id
    actor_id        UUID,                     -- who triggered the event
    actor_type      TEXT DEFAULT 'user',      -- 'user', 'system', 'api_client'
    institution_id  UUID,                     -- tenant context
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Ensure ordered, gap-free sequences per stream
    UNIQUE(stream_id, event_version)
);

-- Primary query path: replay events for a given aggregate
CREATE INDEX idx_events_stream ON events(stream_id, event_version);

-- Secondary query paths
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_created ON events(created_at);
CREATE INDEX idx_events_institution ON events(institution_id);
CREATE INDEX idx_events_actor ON events(actor_id);

-- GIN index on payload for querying event content
CREATE INDEX idx_events_payload ON events USING GIN(payload jsonb_path_ops);

-- Snapshots: periodic state snapshots to avoid replaying all events
CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     TEXT NOT NULL,
    snapshot_version INTEGER NOT NULL,        -- event_version at snapshot time
    state           JSONB NOT NULL,           -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);
```

### Event Type Catalogue

The following event types are used across the system. Each event's `payload` follows a specific schema.

```sql
-- Reference table documenting all event types (not enforced by FK, used for documentation/validation)
CREATE TABLE event_type_registry (
    event_type      TEXT PRIMARY KEY,
    stream_type     TEXT NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,          -- JSON Schema for the event payload
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example event types and their payloads:
--
-- DatasetCreated:
-- {
--   "title": "Climate Change Impacts on Alpine Glaciers",
--   "publisher": "University of Zurich",
--   "resource_type_general": "Dataset",
--   "owner_id": "550e8400-e29b-41d4-a716-446655440000"
-- }
--
-- MetadataUpdated:
-- {
--   "field": "description",
--   "old_value": null,
--   "new_value": "Multi-year observational dataset covering...",
--   "datacite_property": "17"
-- }
--
-- CreatorAdded:
-- {
--   "creator_name": "Dr. Anna Schmidt",
--   "name_type": "Personal",
--   "orcid": "0000-0002-1825-0097",
--   "affiliation": "University of Zurich",
--   "affiliation_ror": "https://ror.org/02crff812",
--   "sort_order": 1
-- }
--
-- FileUploaded:
-- {
--   "filename": "glacier_measurements_2024.csv",
--   "media_type": "text/csv",
--   "byte_size": 15234567,
--   "checksum_sha256": "a1b2c3d4...",
--   "storage_path": "s3://rdm-data/datasets/abc123/v1/glacier_measurements_2024.csv"
-- }
--
-- FileRemoved:
-- {
--   "filename": "glacier_measurements_2024_draft.csv",
--   "reason": "Replaced with corrected version"
-- }
--
-- DOIMinted:
-- {
--   "doi": "10.5281/zenodo.12345678",
--   "concept_doi": "10.5281/zenodo.12345600",
--   "datacite_response": { ... }
-- }
--
-- DatasetPublished:
-- {
--   "version_number": 1,
--   "licence_spdx": "CC-BY-4.0",
--   "embargo_date": null
-- }
--
-- DatasetEmbargoed:
-- {
--   "embargo_until": "2026-12-31",
--   "reason": "Under review for journal publication"
-- }
--
-- AccessGranted:
-- {
--   "grantee_id": "...",
--   "access_level": "download",
--   "expires_at": "2027-01-01T00:00:00Z"
-- }
--
-- FAIRAssessed:
-- {
--   "overall_score": 78.5,
--   "findable": 85.0,
--   "accessible": 70.0,
--   "interoperable": 80.0,
--   "reusable": 75.0,
--   "recommendations": ["Add geolocation metadata", "Link to related publications"]
-- }
--
-- PreservationAction:
-- {
--   "premis_event_type": "fixity_check",
--   "premis_outcome": "success",
--   "premis_detail": "SHA-256 checksum verified for all 12 files",
--   "agent_type": "software",
--   "agent_name": "rdm-preservation-worker v2.1"
-- }
--
-- DMPCreated:
-- {
--   "title": "Data Management Plan for Alpine Glacier Study",
--   "funder_template": "NSF-GEO-2025",
--   "language": "eng"
-- }
--
-- DMPSubmitted:
-- {
--   "submitted_to": "NSF",
--   "grant_number": "GEO-2025-12345"
-- }
--
-- PackageSubmitted (OAIS SIP):
-- {
--   "package_type": "SIP",
--   "format": "BagIt",
--   "byte_size": 1073741824,
--   "file_count": 45
-- }
--
-- PackageArchived (OAIS AIP):
-- {
--   "package_type": "AIP",
--   "ocfl_object_id": "ark:/99999/abc123",
--   "storage_root": "s3://rdm-archive/ocfl/"
-- }
```

## Read Models (Query Side)

These tables are materialised projections, rebuilt from the event stream. They are denormalised for fast reads and can be dropped and rebuilt at any time.

```sql
-- ============================================================
-- READ MODEL: Current dataset state
-- ============================================================
CREATE TABLE rm_datasets (
    id                  UUID PRIMARY KEY,     -- same as stream_id
    institution_id      UUID NOT NULL,
    owner_id            UUID NOT NULL,
    doi                 TEXT,
    concept_doi         TEXT,
    version_number      INTEGER NOT NULL DEFAULT 1,
    title               TEXT NOT NULL,
    publisher           TEXT NOT NULL,
    publication_year    INTEGER,
    resource_type       TEXT,
    description         TEXT,
    language            TEXT,
    licence_spdx        TEXT,
    status              TEXT NOT NULL DEFAULT 'draft',
    embargo_date        DATE,
    fair_score          NUMERIC(5,2),
    published_at        TIMESTAMPTZ,
    last_event_version  INTEGER NOT NULL,     -- for optimistic concurrency
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_rm_datasets_institution ON rm_datasets(institution_id);
CREATE INDEX idx_rm_datasets_doi ON rm_datasets(doi) WHERE doi IS NOT NULL;
CREATE INDEX idx_rm_datasets_status ON rm_datasets(status);

-- ============================================================
-- READ MODEL: Dataset creators (denormalised)
-- ============================================================
CREATE TABLE rm_dataset_creators (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES rm_datasets(id) ON DELETE CASCADE,
    creator_name    TEXT NOT NULL,
    given_name      TEXT,
    family_name     TEXT,
    orcid           TEXT,
    affiliation     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_rm_creators_dataset ON rm_dataset_creators(dataset_id);

-- ============================================================
-- READ MODEL: Dataset files
-- ============================================================
CREATE TABLE rm_dataset_files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES rm_datasets(id) ON DELETE CASCADE,
    filename        TEXT NOT NULL,
    media_type      TEXT,
    byte_size       BIGINT,
    checksum_sha256 TEXT,
    storage_path    TEXT NOT NULL,
    uploaded_at     TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_rm_files_dataset ON rm_dataset_files(dataset_id);

-- ============================================================
-- READ MODEL: Full-text search
-- ============================================================
CREATE TABLE rm_search (
    dataset_id      UUID PRIMARY KEY REFERENCES rm_datasets(id) ON DELETE CASCADE,
    search_vector   TSVECTOR NOT NULL,
    title           TEXT,
    creators_text   TEXT,
    subjects_text   TEXT,
    description     TEXT,
    resource_type   TEXT,
    publication_year INTEGER,
    institution_name TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_search_vector ON rm_search USING GIN(search_vector);

-- ============================================================
-- READ MODEL: Users
-- ============================================================
CREATE TABLE rm_users (
    id              UUID PRIMARY KEY,
    email           TEXT NOT NULL UNIQUE,
    display_name    TEXT NOT NULL,
    orcid           TEXT,
    institution_id  UUID,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- READ MODEL: Institutions
-- ============================================================
CREATE TABLE rm_institutions (
    id              UUID PRIMARY KEY,
    name            TEXT NOT NULL,
    ror_id          TEXT,
    country_code    CHAR(2),
    url             TEXT,
    created_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- READ MODEL: Data Management Plans
-- ============================================================
CREATE TABLE rm_data_management_plans (
    id              UUID PRIMARY KEY,
    institution_id  UUID NOT NULL,
    owner_id        UUID NOT NULL,
    title           TEXT NOT NULL,
    funder_template TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- READ MODEL: FAIR assessment history
-- ============================================================
CREATE TABLE rm_fair_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES rm_datasets(id) ON DELETE CASCADE,
    overall_score   NUMERIC(5,2) NOT NULL,
    findable_score  NUMERIC(5,2),
    accessible_score NUMERIC(5,2),
    interoperable_score NUMERIC(5,2),
    reusable_score  NUMERIC(5,2),
    recommendations JSONB DEFAULT '[]',
    assessed_at     TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_rm_fair_dataset ON rm_fair_assessments(dataset_id);

-- ============================================================
-- READ MODEL: Access control (current state)
-- ============================================================
CREATE TABLE rm_dataset_access (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES rm_datasets(id) ON DELETE CASCADE,
    grantee_id      UUID,
    access_level    TEXT NOT NULL,
    expires_at      TIMESTAMPTZ,
    granted_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_rm_access_dataset ON rm_dataset_access(dataset_id);
CREATE INDEX idx_rm_access_grantee ON rm_dataset_access(grantee_id);

-- ============================================================
-- READ MODEL: Preservation status
-- ============================================================
CREATE TABLE rm_preservation_status (
    dataset_id          UUID PRIMARY KEY REFERENCES rm_datasets(id) ON DELETE CASCADE,
    has_sip             BOOLEAN NOT NULL DEFAULT false,
    has_aip             BOOLEAN NOT NULL DEFAULT false,
    last_fixity_check   TIMESTAMPTZ,
    fixity_status       TEXT,
    ocfl_object_id      TEXT,
    ocfl_head_version   TEXT,
    total_preserved_bytes BIGINT DEFAULT 0
);
```

## Temporal Query Examples

```sql
-- "What was the title of dataset X on 2025-06-15?"
-- Replay MetadataUpdated events for the 'title' field up to that date.
SELECT payload->>'new_value' AS title
FROM events
WHERE stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_type IN ('DatasetCreated', 'MetadataUpdated')
  AND (event_type = 'DatasetCreated' OR payload->>'field' = 'title')
  AND created_at <= '2025-06-15T23:59:59Z'
ORDER BY event_version DESC
LIMIT 1;

-- "Show the complete provenance chain for dataset X"
SELECT event_type, created_at, actor_id, payload
FROM events
WHERE stream_id = '550e8400-e29b-41d4-a716-446655440000'
ORDER BY event_version;

-- "List all PREMIS preservation events for dataset X"
SELECT
    payload->>'premis_event_type' AS event_type,
    payload->>'premis_outcome'    AS outcome,
    payload->>'premis_detail'     AS detail,
    created_at
FROM events
WHERE stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_type = 'PreservationAction'
ORDER BY event_version;

-- "Which datasets had their access changed in the last 30 days?"
SELECT DISTINCT stream_id, payload->>'grantee_id' AS grantee
FROM events
WHERE event_type IN ('AccessGranted', 'AccessRevoked')
  AND created_at >= now() - INTERVAL '30 days';

-- "Reconstruct the FAIR score trend for dataset X over time"
SELECT
    payload->>'overall_score' AS score,
    created_at AS assessed_at
FROM events
WHERE stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_type = 'FAIRAssessed'
ORDER BY event_version;
```

## Event Projection Logic (Pseudocode)

```sql
-- Example: Projecting DatasetCreated + MetadataUpdated events into rm_datasets
-- This would run as a background worker processing new events.

-- Step 1: Get last processed event for this projection
-- Step 2: Fetch new events since last processed
-- Step 3: For each event, update the read model:

-- ON DatasetCreated:
INSERT INTO rm_datasets (id, institution_id, owner_id, title, publisher, resource_type, status, last_event_version, created_at, updated_at)
VALUES (
    event.stream_id,
    event.institution_id,
    (event.payload->>'owner_id')::UUID,
    event.payload->>'title',
    event.payload->>'publisher',
    event.payload->>'resource_type_general',
    'draft',
    event.event_version,
    event.created_at,
    event.created_at
);

-- ON MetadataUpdated (e.g., field = 'description'):
UPDATE rm_datasets
SET description = event.payload->>'new_value',
    last_event_version = event.event_version,
    updated_at = event.created_at
WHERE id = event.stream_id;

-- ON DatasetPublished:
UPDATE rm_datasets
SET status = 'published',
    published_at = event.created_at,
    version_number = (event.payload->>'version_number')::INTEGER,
    licence_spdx = event.payload->>'licence_spdx',
    last_event_version = event.event_version,
    updated_at = event.created_at
WHERE id = event.stream_id;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (Write Side) | 3 | events, snapshots, event_type_registry |
| Read Model: Datasets | 3 | rm_datasets, rm_dataset_creators, rm_dataset_files |
| Read Model: Search | 1 | rm_search |
| Read Model: Identity | 2 | rm_users, rm_institutions |
| Read Model: DMP | 1 | rm_data_management_plans |
| Read Model: FAIR | 1 | rm_fair_assessments |
| Read Model: Access | 1 | rm_dataset_access |
| Read Model: Preservation | 1 | rm_preservation_status |
| **Total** | **13** | 3 write-side + 10 read-side projections |

---

## Key Design Decisions

1. **Single event store table** -- all domain events (datasets, DMPs, users, collections, preservation) share one `events` table. This simplifies event replay, cross-aggregate correlation, and infrastructure. The `stream_type` column enables filtered replay per aggregate type.

2. **PREMIS events are regular events** -- preservation actions (fixity checks, format migrations, ingestion) are stored as events with `event_type = 'PreservationAction'` and PREMIS-standard fields in the payload. There is no separate PREMIS table; the event store IS the preservation log.

3. **Snapshots for performance** -- replaying thousands of events per dataset would be slow. The `snapshots` table stores periodic aggregate state snapshots so replay only needs to process events since the last snapshot. Snapshots are created every 100 events or every 24 hours.

4. **Read models are disposable** -- every `rm_*` table can be dropped and rebuilt from the event store. This means schema changes to read models are non-destructive: add a new column, rebuild the projection, and the new field is populated from historical events.

5. **Dataset versioning is implicit** -- a new version is simply a `DatasetVersionCreated` event that starts a new event subsequence within the same stream. The `rm_datasets` read model shows the current version, but any past version can be reconstructed by replaying events up to the relevant `DatasetPublished` event.

6. **No foreign keys on write side** -- the event store has no foreign keys to read model tables. This ensures write-side performance is unaffected by read model changes. Referential integrity is maintained by the application layer and validated during event processing.

7. **JSONB payload with schema registry** -- event payloads are stored as JSONB for flexibility, but the `event_type_registry` table documents the expected JSON Schema for each event type. This enables runtime validation and schema evolution tracking.

8. **Temporal queries without bi-temporal tables** -- because every state change is an event with a timestamp, temporal queries are replay operations rather than requiring separate "valid_from / valid_to" columns on every table. This is simpler to implement but requires event replay for historical queries.
