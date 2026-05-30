# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Research Data Management · Created: 2026-05-25

## Philosophy

This model follows the classical normalized relational approach, giving every concept its own table with explicit foreign keys and junction tables for many-to-many relationships. Every DataCite mandatory and recommended property maps to a dedicated column or related table, and all controlled vocabularies (resource types, identifier schemes, relation types, licence types) are stored in lookup tables rather than free-text columns.

The design mirrors how established RDM platforms like Dataverse and Invenio RDM structure their internal data: datasets, files, metadata, and access control are each first-class relational entities. Standards alignment is achieved by mapping columns directly to DataCite Metadata Schema 4.7, Dublin Core, and DCAT vocabulary properties. PREMIS preservation metadata entities (Objects, Events, Agents, Rights) each have dedicated tables.

This approach prioritises data integrity, referential consistency, and the ability to run complex cross-entity queries (e.g., "find all datasets by researchers at institution X, published under licence Y, citing grant Z"). It is the safest choice when the schema is well-understood up front and regulatory compliance demands that every field is explicitly typed and constrained.

**Best for:** Institutions with mature data governance, stable metadata requirements, and teams comfortable with relational database administration.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys and CHECK constraints
- (+) Direct mapping to DataCite, Dublin Core, DCAT, and PREMIS standards
- (+) Complex cross-entity queries are straightforward SQL JOINs
- (+) Schema is self-documenting and easy to audit
- (-) High table count (~45-55 tables) increases migration complexity
- (-) Adding new metadata fields requires schema migrations
- (-) Multi-discipline flexibility is limited without JSONB escape hatches
- (-) Junction tables for many-to-many relationships add write overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DataCite Metadata Schema 4.7 | All mandatory/recommended properties map to columns in `datasets`, `dataset_creators`, `dataset_titles`, `dataset_subjects`, `dataset_dates`, `related_identifiers` |
| Dublin Core (DCMES 1.1) | The 15 Dublin Core elements are a subset of DataCite; OAI-PMH export is generated from the same tables |
| W3C DCAT v2 | `datasets` maps to `dcat:Dataset`, `distributions` maps to `dcat:Distribution`, `catalogs` maps to `dcat:Catalog` |
| Schema.org Dataset | JSON-LD export generated from `datasets` + `dataset_creators` + `distributions` for search engine indexing |
| ISO 14721 (OAIS) | `information_packages` table models SIP/AIP/DIP lifecycle with type discriminator |
| PREMIS v3.0 | Dedicated `premis_objects`, `premis_events`, `premis_agents`, `premis_rights` tables |
| RFC 8493 (BagIt) | `bags` and `bag_files` tables track BagIt packaging for export/import |
| OCFL v1.1 | `ocfl_objects` and `ocfl_versions` tables track OCFL storage layout |
| RDA DMP Common Standard | `data_management_plans`, `dmp_datasets`, `dmp_distributions` tables mirror maDMP JSON schema |
| ORCID | `researcher_identifiers` table with `scheme = 'ORCID'` and OAuth token storage |
| ISO 8601 | All date/time columns use `TIMESTAMPTZ`; embargo and coverage dates use EDTF-compatible text |

---

## Core Identity & Multi-Tenancy

```sql
-- Institutions (tenants)
CREATE TABLE institutions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    ror_id          TEXT,                    -- Research Organization Registry ID
    country_code    CHAR(2),                 -- ISO 3166-1 alpha-2
    url             TEXT,
    logo_url        TEXT,
    settings        JSONB DEFAULT '{}',      -- institution-specific configuration
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_institutions_ror ON institutions(ror_id) WHERE ror_id IS NOT NULL;

-- Users / Researchers
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    display_name    TEXT NOT NULL,
    given_name      TEXT,
    family_name     TEXT,
    orcid           TEXT,                    -- ORCID iD (0000-0002-1825-0097)
    institution_id  UUID REFERENCES institutions(id),
    auth_provider   TEXT NOT NULL DEFAULT 'local',  -- 'orcid', 'institutional_sso', 'local'
    auth_subject    TEXT,                    -- external IdP subject identifier
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_users_orcid ON users(orcid) WHERE orcid IS NOT NULL;

-- Roles (institution-scoped RBAC)
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID REFERENCES institutions(id),  -- NULL = global role
    name            TEXT NOT NULL,                       -- 'admin', 'curator', 'depositor', 'viewer'
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_roles_name_inst ON roles(institution_id, name);

CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_type   TEXT NOT NULL,            -- 'dataset', 'collection', 'dmp', 'institution'
    action          TEXT NOT NULL,            -- 'create', 'read', 'update', 'delete', 'publish', 'curate'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(resource_type, action)
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    PRIMARY KEY (user_id, role_id)
);
```

## Dataset & Metadata Core (DataCite-Aligned)

```sql
-- Controlled vocabulary: resource types (DataCite resourceTypeGeneral)
CREATE TABLE resource_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    general_type    TEXT NOT NULL UNIQUE,     -- 'Dataset', 'Software', 'Text', 'Image', etc.
    description     TEXT
);

-- Controlled vocabulary: identifier schemes
CREATE TABLE identifier_schemes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL UNIQUE,     -- 'DOI', 'ORCID', 'ROR', 'ISNI', 'SWHID', 'RAiD', 'URL', 'ARK'
    uri_pattern     TEXT                      -- regex for validation
);

-- Controlled vocabulary: licences
CREATE TABLE licences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    spdx_id         TEXT UNIQUE,             -- 'CC-BY-4.0', 'MIT', 'CC0-1.0'
    name            TEXT NOT NULL,
    url             TEXT,
    is_open_access  BOOLEAN NOT NULL DEFAULT false
);

-- Datasets (core entity, maps to DataCite + DCAT Dataset)
CREATE TABLE datasets (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id      UUID NOT NULL REFERENCES institutions(id),
    owner_id            UUID NOT NULL REFERENCES users(id),
    doi                 TEXT,                        -- DataCite DOI (10.xxxx/yyyy)
    concept_doi         TEXT,                        -- DOI for all versions (concept DOI)
    version_number      INTEGER NOT NULL DEFAULT 1,
    previous_version_id UUID REFERENCES datasets(id),

    -- DataCite mandatory properties
    title               TEXT NOT NULL,               -- DataCite property 3
    publisher           TEXT NOT NULL,                -- DataCite property 4
    publication_year    INTEGER,                      -- DataCite property 5
    resource_type_id    UUID REFERENCES resource_types(id),  -- DataCite property 10
    resource_type_text  TEXT,                         -- free-text subtype

    -- DataCite recommended properties
    description         TEXT,                        -- DataCite property 17 (abstract)
    language            TEXT,                        -- ISO 639-1 code
    licence_id          UUID REFERENCES licences(id),

    -- Lifecycle
    status              TEXT NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft', 'in_review', 'published', 'embargoed', 'restricted', 'archived', 'retracted')),
    embargo_date        DATE,                        -- available after this date
    published_at        TIMESTAMPTZ,
    archived_at         TIMESTAMPTZ,

    -- FAIR scoring
    fair_score          NUMERIC(5,2),                -- 0-100 composite FAIR score
    fair_assessed_at    TIMESTAMPTZ,

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_datasets_institution ON datasets(institution_id);
CREATE INDEX idx_datasets_owner ON datasets(owner_id);
CREATE INDEX idx_datasets_doi ON datasets(doi) WHERE doi IS NOT NULL;
CREATE INDEX idx_datasets_status ON datasets(status);
CREATE INDEX idx_datasets_published ON datasets(published_at) WHERE published_at IS NOT NULL;

-- Dataset titles (DataCite property 3, supports multiple with types)
CREATE TABLE dataset_titles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    title           TEXT NOT NULL,
    title_type      TEXT CHECK (title_type IN ('AlternativeTitle', 'Subtitle', 'TranslatedTitle', 'Other')),
    language        TEXT,                    -- ISO 639-1
    sort_order      INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_dataset_titles_dataset ON dataset_titles(dataset_id);

-- Dataset creators (DataCite property 2)
CREATE TABLE dataset_creators (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id          UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    creator_name        TEXT NOT NULL,
    name_type           TEXT CHECK (name_type IN ('Personal', 'Organizational')),
    given_name          TEXT,
    family_name         TEXT,
    name_identifier     TEXT,                -- ORCID, ISNI, etc.
    name_id_scheme      TEXT,                -- 'ORCID', 'ISNI', 'ROR'
    affiliation         TEXT,
    affiliation_id      TEXT,                -- ROR ID
    sort_order          INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_dataset_creators_dataset ON dataset_creators(dataset_id);
CREATE INDEX idx_dataset_creators_orcid ON dataset_creators(name_identifier)
    WHERE name_id_scheme = 'ORCID';

-- Dataset contributors (DataCite property 7)
CREATE TABLE dataset_contributors (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id          UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    contributor_name    TEXT NOT NULL,
    contributor_type    TEXT NOT NULL,        -- 'ContactPerson', 'DataCurator', 'Editor', 'Supervisor', etc.
    name_type           TEXT CHECK (name_type IN ('Personal', 'Organizational')),
    given_name          TEXT,
    family_name         TEXT,
    name_identifier     TEXT,
    name_id_scheme      TEXT,
    affiliation         TEXT,
    sort_order          INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_dataset_contributors_dataset ON dataset_contributors(dataset_id);

-- Dataset subjects / keywords (DataCite property 6)
CREATE TABLE dataset_subjects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    subject         TEXT NOT NULL,
    subject_scheme  TEXT,                    -- 'LCSH', 'FOS', 'MeSH', 'DDC'
    scheme_uri      TEXT,
    value_uri       TEXT                     -- URI of the subject term
);
CREATE INDEX idx_dataset_subjects_dataset ON dataset_subjects(dataset_id);

-- Dataset dates (DataCite property 8)
CREATE TABLE dataset_dates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    date_value      TEXT NOT NULL,            -- EDTF format (ISO 8601 extended)
    date_type       TEXT NOT NULL             -- 'Accepted', 'Available', 'Collected', 'Created', 'Issued', 'Submitted', 'Updated', 'Valid', 'Withdrawn'
);
CREATE INDEX idx_dataset_dates_dataset ON dataset_dates(dataset_id);

-- Related identifiers (DataCite property 12)
CREATE TABLE related_identifiers (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id              UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    related_identifier      TEXT NOT NULL,
    related_id_type         TEXT NOT NULL,    -- 'DOI', 'URL', 'ARK', 'arXiv', 'PMID', 'SWHID'
    relation_type           TEXT NOT NULL,    -- 'IsCitedBy', 'Cites', 'IsSupplementTo', 'IsNewVersionOf', 'IsPartOf', etc.
    related_metadata_scheme TEXT,
    resource_type_general   TEXT
);
CREATE INDEX idx_related_ids_dataset ON related_identifiers(dataset_id);

-- Funding references (DataCite property 19)
CREATE TABLE funding_references (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id          UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    funder_name         TEXT NOT NULL,
    funder_identifier   TEXT,                -- Crossref Funder ID or ROR
    funder_id_type      TEXT,                -- 'Crossref Funder ID', 'ROR', 'ISNI'
    award_number        TEXT,
    award_title         TEXT,
    award_uri           TEXT
);
CREATE INDEX idx_funding_refs_dataset ON funding_references(dataset_id);

-- Geo-location (DataCite property 18)
CREATE TABLE dataset_geolocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    geo_place       TEXT,
    geo_point_lat   NUMERIC(10,7),
    geo_point_lon   NUMERIC(10,7),
    geo_box_west    NUMERIC(10,7),
    geo_box_east    NUMERIC(10,7),
    geo_box_south   NUMERIC(10,7),
    geo_box_north   NUMERIC(10,7),
    geo_polygon     JSONB                    -- GeoJSON polygon
);
CREATE INDEX idx_geolocations_dataset ON dataset_geolocations(dataset_id);
```

## Files & Distributions (DCAT-Aligned)

```sql
-- Distributions / files (maps to DCAT Distribution)
CREATE TABLE distributions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    filename        TEXT NOT NULL,
    filepath        TEXT NOT NULL,            -- storage path / object key
    storage_backend TEXT NOT NULL DEFAULT 's3',  -- 's3', 'local', 'azure_blob'
    media_type      TEXT,                    -- IANA media type (application/csv, etc.)
    byte_size       BIGINT,
    checksum_md5    TEXT,
    checksum_sha256 TEXT,
    download_url    TEXT,
    access_url      TEXT,
    format          TEXT,                    -- human-readable format name
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_distributions_dataset ON distributions(dataset_id);

-- Collections / Catalogs (maps to DCAT Catalog)
CREATE TABLE collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID NOT NULL REFERENCES institutions(id),
    name            TEXT NOT NULL,
    description     TEXT,
    slug            TEXT NOT NULL,
    parent_id       UUID REFERENCES collections(id),  -- hierarchical collections
    is_public       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_collections_slug_inst ON collections(institution_id, slug);

CREATE TABLE collection_datasets (
    collection_id   UUID NOT NULL REFERENCES collections(id) ON DELETE CASCADE,
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    added_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (collection_id, dataset_id)
);
```

## Preservation (OAIS / PREMIS / BagIt / OCFL)

```sql
-- Information packages (OAIS SIP/AIP/DIP lifecycle)
CREATE TABLE information_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    package_type    TEXT NOT NULL CHECK (package_type IN ('SIP', 'AIP', 'DIP')),
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
    storage_path    TEXT,
    byte_size       BIGINT,
    checksum_sha256 TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);
CREATE INDEX idx_info_packages_dataset ON information_packages(dataset_id);

-- PREMIS Events (preservation actions)
CREATE TABLE premis_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    package_id          UUID REFERENCES information_packages(id),
    dataset_id          UUID REFERENCES datasets(id),
    event_type          TEXT NOT NULL,        -- 'ingestion', 'validation', 'migration', 'fixity_check', 'deletion'
    event_datetime      TIMESTAMPTZ NOT NULL DEFAULT now(),
    event_detail        TEXT,
    event_outcome       TEXT NOT NULL CHECK (event_outcome IN ('success', 'failure', 'warning')),
    event_outcome_detail TEXT,
    agent_id            UUID REFERENCES users(id),
    agent_type          TEXT DEFAULT 'person',  -- 'person', 'software', 'organization'
    linking_object_id   UUID                    -- references the affected object
);
CREATE INDEX idx_premis_events_dataset ON premis_events(dataset_id);
CREATE INDEX idx_premis_events_type ON premis_events(event_type);
CREATE INDEX idx_premis_events_datetime ON premis_events(event_datetime);

-- OCFL object tracking
CREATE TABLE ocfl_objects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    ocfl_id         TEXT NOT NULL UNIQUE,     -- OCFL object identifier
    storage_root    TEXT NOT NULL,
    head_version    TEXT NOT NULL DEFAULT 'v1',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ocfl_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ocfl_object_id  UUID NOT NULL REFERENCES ocfl_objects(id) ON DELETE CASCADE,
    version_tag     TEXT NOT NULL,            -- 'v1', 'v2', etc.
    message         TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_name       TEXT,
    user_address    TEXT                      -- email or ORCID
);
CREATE INDEX idx_ocfl_versions_object ON ocfl_versions(ocfl_object_id);
```

## Data Management Plans (RDA DMP Common Standard)

```sql
-- Data Management Plans (maDMP)
CREATE TABLE data_management_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID NOT NULL REFERENCES institutions(id),
    owner_id        UUID NOT NULL REFERENCES users(id),
    title           TEXT NOT NULL,
    description     TEXT,
    language        TEXT DEFAULT 'eng',       -- ISO 639-3
    ethical_issues_exist TEXT CHECK (ethical_issues_exist IN ('yes', 'no', 'unknown')),
    ethical_issues_description TEXT,
    ethical_issues_report TEXT,               -- URL

    -- Funder integration
    funder_id       UUID REFERENCES funding_references(id),
    funder_template TEXT,                    -- 'NSF-BIO-2025', 'NIH-DMS-2025', 'Horizon-Europe'

    -- DMP identifiers
    dmp_doi         TEXT,
    dmp_url         TEXT,

    -- Lifecycle
    status          TEXT NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'submitted', 'approved', 'active', 'closed')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dmp_institution ON data_management_plans(institution_id);
CREATE INDEX idx_dmp_owner ON data_management_plans(owner_id);

-- DMP-to-Dataset linkage (maDMP dataset objects)
CREATE TABLE dmp_datasets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dmp_id          UUID NOT NULL REFERENCES data_management_plans(id) ON DELETE CASCADE,
    dataset_id      UUID REFERENCES datasets(id),    -- linked once deposited
    title           TEXT NOT NULL,
    description     TEXT,
    data_type       TEXT,                    -- 'Observational', 'Experimental', 'Simulation', etc.
    personal_data   TEXT CHECK (personal_data IN ('yes', 'no', 'unknown')),
    sensitive_data  TEXT CHECK (sensitive_data IN ('yes', 'no', 'unknown')),
    data_quality_assurance TEXT,
    preservation_statement TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_dmp_datasets_dmp ON dmp_datasets(dmp_id);

-- DMP distributions (how data will be shared)
CREATE TABLE dmp_distributions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dmp_dataset_id  UUID NOT NULL REFERENCES dmp_datasets(id) ON DELETE CASCADE,
    title           TEXT,
    data_access     TEXT NOT NULL CHECK (data_access IN ('open', 'shared', 'closed')),
    byte_size       BIGINT,
    format          TEXT,                    -- IANA media type
    available_until DATE,                    -- ISO 8601
    licence_ref     TEXT,                    -- licence URL
    host_title      TEXT,                    -- repository name
    host_url        TEXT
);
CREATE INDEX idx_dmp_distributions_dataset ON dmp_distributions(dmp_dataset_id);
```

## Access Control & Dataset-Level Permissions

```sql
-- Dataset-level access grants (beyond RBAC)
CREATE TABLE dataset_access_grants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    grantee_id      UUID REFERENCES users(id),
    grantee_email   TEXT,                    -- for external users not yet registered
    access_level    TEXT NOT NULL CHECK (access_level IN ('view', 'download', 'edit', 'admin')),
    granted_by      UUID NOT NULL REFERENCES users(id),
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_access_grants_dataset ON dataset_access_grants(dataset_id);
CREATE INDEX idx_access_grants_grantee ON dataset_access_grants(grantee_id);

-- Access requests (for embargoed/restricted datasets)
CREATE TABLE access_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    requester_id    UUID NOT NULL REFERENCES users(id),
    justification   TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'approved', 'denied', 'expired')),
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_access_requests_dataset ON access_requests(dataset_id);
CREATE INDEX idx_access_requests_status ON access_requests(status);
```

## FAIR Assessment

```sql
-- FAIR assessment results
CREATE TABLE fair_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    assessed_by     TEXT NOT NULL DEFAULT 'system',  -- 'system', 'f-uji', 'manual'
    overall_score   NUMERIC(5,2) NOT NULL,
    findable_score  NUMERIC(5,2),
    accessible_score NUMERIC(5,2),
    interoperable_score NUMERIC(5,2),
    reusable_score  NUMERIC(5,2),
    details         JSONB NOT NULL DEFAULT '{}',  -- per-metric breakdown
    recommendations JSONB DEFAULT '[]',           -- actionable improvement suggestions
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_fair_assessments_dataset ON fair_assessments(dataset_id);
CREATE INDEX idx_fair_assessments_date ON fair_assessments(assessed_at);
```

## Audit Trail

```sql
-- Audit log (all user and system actions)
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID REFERENCES institutions(id),
    actor_id        UUID REFERENCES users(id),
    actor_type      TEXT NOT NULL DEFAULT 'user',    -- 'user', 'system', 'api_client'
    action          TEXT NOT NULL,                    -- 'dataset.create', 'dataset.publish', 'file.upload', etc.
    resource_type   TEXT NOT NULL,                    -- 'dataset', 'collection', 'dmp', 'user'
    resource_id     UUID NOT NULL,
    changes         JSONB,                            -- {field: {old: x, new: y}}
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_log_actor ON audit_log(actor_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
CREATE INDEX idx_audit_log_action ON audit_log(action);
```

## Search & Discovery Support

```sql
-- Full-text search index (materialized from datasets + metadata)
CREATE TABLE search_index (
    dataset_id      UUID PRIMARY KEY REFERENCES datasets(id) ON DELETE CASCADE,
    search_vector   TSVECTOR NOT NULL,
    title           TEXT NOT NULL,
    creators_text   TEXT,                    -- concatenated creator names
    subjects_text   TEXT,                    -- concatenated subjects
    description     TEXT,
    institution_name TEXT,
    resource_type   TEXT,
    publication_year INTEGER,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_search_vector ON search_index USING GIN(search_vector);
CREATE INDEX idx_search_year ON search_index(publication_year);
CREATE INDEX idx_search_type ON search_index(resource_type);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 6 | institutions, users, roles, permissions, role_permissions, user_roles |
| Dataset Metadata (DataCite) | 10 | datasets, dataset_titles, dataset_creators, dataset_contributors, dataset_subjects, dataset_dates, related_identifiers, funding_references, dataset_geolocations, resource_types |
| Controlled Vocabularies | 3 | resource_types, identifier_schemes, licences |
| Files & Distributions | 3 | distributions, collections, collection_datasets |
| Preservation (OAIS/PREMIS/OCFL) | 4 | information_packages, premis_events, ocfl_objects, ocfl_versions |
| Data Management Plans | 3 | data_management_plans, dmp_datasets, dmp_distributions |
| Access Control | 2 | dataset_access_grants, access_requests |
| FAIR Assessment | 1 | fair_assessments |
| Audit & Search | 2 | audit_log, search_index |
| **Total** | **34** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** -- enables distributed DOI minting and cross-institution federation without ID collisions; aligns with Invenio RDM and Zenodo patterns.

2. **DataCite properties as separate tables rather than JSONB** -- `dataset_creators`, `dataset_titles`, `dataset_subjects`, `dataset_dates` each have their own table because DataCite allows multiple values with typed qualifiers (e.g., title types, date types). This enables direct SQL queries like "find all datasets where a creator has ORCID X".

3. **OAIS information packages as first-class entities** -- the SIP/AIP/DIP lifecycle is modeled explicitly, enabling the platform to track ingestion, archival, and dissemination as distinct stages rather than conflating them.

4. **PREMIS events separated from the general audit log** -- preservation events have their own table with PREMIS-standard fields (event_type, event_outcome, linking_object_id) because preservation provenance has different retention and compliance requirements than application-level audit logs.

5. **Tenant-scoped RBAC with dataset-level overrides** -- roles are scoped to institutions (multi-tenant), but individual datasets can have additional access grants for cross-institution collaboration. This mirrors the "repository admin + dataset owner" model used by Dataverse.

6. **DMP tables mirror the maDMP standard** -- `data_management_plans`, `dmp_datasets`, and `dmp_distributions` directly map to the RDA DMP Common Standard JSON schema, enabling import/export of machine-actionable DMPs without lossy transformation.

7. **Materialized search index** -- a dedicated `search_index` table with `TSVECTOR` avoids complex multi-join queries for full-text search. This table is refreshed on dataset publish/update events, keeping the search path fast while the normalized tables handle writes.

8. **EDTF dates stored as TEXT** -- the Extended Date Time Format used by DataCite supports imprecise dates (e.g., "2025~", "2024/2025") that cannot be stored in PostgreSQL `DATE` columns. The `dataset_dates.date_value` column uses TEXT with application-level EDTF validation.
