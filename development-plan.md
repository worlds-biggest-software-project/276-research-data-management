# Research Data Management — Phased Development Plan

> Project: 276-research-data-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan describes an AI-native, open-source, FAIR-compliant research data management platform. It supports both self-hosted institutional deployment and SaaS delivery. The architecture is a Python REST API backed by PostgreSQL, an async worker for long-running tasks (DOI minting, FAIR assessment, preservation packaging, AI metadata generation), S3-compatible object storage for data files, and a server-rendered web UI. The data model follows **Data Model Suggestion 3 — Hybrid Relational + JSONB**, which mirrors the actual Invenio RDM / Zenodo architecture: relational columns for operational queries, JSONB for the full DataCite-aligned metadata record and discipline-specific extensions.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | The domain is metadata-, AI-, and integration-heavy. Python has first-class libraries for every external system in this space: `datacite` (DOI minting), `python-orcid`, `boto3` (S3), `bagit` (RFC 8493), `lxml` (OAI-PMH/DDI XML), plus the OpenAI/Anthropic SDKs for the AI-native features. Invenio RDM — the closest reference architecture — is Python. |
| API framework | FastAPI | Async-native (needed for streaming uploads and concurrent calls to DataCite/ORCID/LLM APIs), generates an OpenAPI 3.1 spec automatically (a stated requirement), and uses Pydantic v2 for request/response validation and JSON Schema metadata validation in the same models. |
| ORM / DB toolkit | SQLAlchemy 2.0 (async) + Alembic | SQLAlchemy 2.0 has mature async support and native PostgreSQL JSONB column types with GIN-index DDL. Alembic handles migrations. The hybrid model needs both relational columns and JSONB — SQLAlchemy expresses both cleanly. |
| Database | PostgreSQL 16 | The data model relies on JSONB with `jsonb_path_ops` GIN indexes, `TSVECTOR` full-text search, `UUID` PKs (`gen_random_uuid()`), and `INET`/`TIMESTAMPTZ` types. None of this is portable to SQLite, so Postgres is the floor even for local dev (run via Docker Compose). |
| Object storage | S3-compatible (boto3); MinIO for local/self-host | Research datasets are large binary files needing presigned upload/download URLs, multipart uploads, and lifecycle policies for preservation tiers. MinIO gives self-hosters an S3 API without AWS; SaaS uses AWS S3. The `storage_backend` column already anticipates `s3`/`local`/`azure_blob`. |
| Task queue | Celery + Redis | DOI minting, FAIR assessment, OCFL/BagIt packaging, checksum verification, AI metadata generation, and OAI-PMH harvesting are all long-running or rate-limited. Celery is the Python-ecosystem standard; Redis doubles as broker and result backend, and as an API cache. |
| Search | PostgreSQL FTS (MVP) → OpenSearch (v1.1) | The model ships a `search_vector TSVECTOR` column with a maintaining trigger. Postgres FTS covers MVP faceted/full-text search with zero extra infrastructure. OpenSearch is introduced later only when cross-repository federated search and vector similarity are needed. |
| Vector similarity | pgvector extension | Cross-repository dataset linkage (AI-native differentiator) needs embedding similarity search. pgvector keeps embeddings in the same Postgres instance for the MVP scale, avoiding a separate vector DB. |
| LLM provider | Anthropic Claude via SDK, provider-abstracted | AI metadata generation, DMP drafting, and FAIR remediation are core differentiators. All LLM access goes through one internal `LLMClient` interface so the provider is swappable and prompts are centralised and cached. |
| Auth | Authlib (OAuth 2.0 / OIDC) | ORCID (three-legged OAuth 2.0), institutional SSO (OIDC), and local credentials are all required (standards.md: RFC 6749, OIDC, ORCID OAuth). Authlib supports all three with one library. JWTs (`pyjwt`) carry sessions/API tokens. |
| Web UI | Jinja2 server-rendered templates + HTMX + Tailwind | The primary users (data librarians, PIs) need deposit forms, search/browse, and curation dashboards — not a heavy SPA. Server rendering keeps Schema.org JSON-LD and crawlable dataset pages trivial (a discovery requirement). HTMX gives interactivity (faceted search, async upload progress) without an SPA build chain. |
| Validation | Pydantic v2 + `jsonschema` | Pydantic validates API payloads. The `metadata_schemas` registry stores JSON Schema documents validated at runtime with `jsonschema` against the `metadata`/`custom_fields` JSONB — exactly the model's application-layer validation strategy. |
| Containerisation | Docker + Docker Compose | Self-hosted institutional deployment is a stated requirement. Compose orchestrates api, worker, postgres, redis, minio for local dev and small self-host; the same images deploy to k8s for SaaS scale. |
| Testing | pytest + pytest-asyncio + testcontainers + respx | pytest is the Python standard. `testcontainers` spins up real Postgres/Redis/MinIO for integration tests. `respx` mocks the httpx calls to DataCite/ORCID/LLM so tests run without live external accounts. |
| Code quality | Ruff (lint + format) + mypy | Ruff replaces flake8/black/isort in one fast tool. mypy enforces type safety across the metadata-mapping code where mistakes are easy and costly. |
| Package manager | uv | Fast, reproducible installs and lockfile; manages the project venv and dependency resolution. |
| Key libraries | `datacite`, `python-orcid`, `bagit`, `boto3`, `lxml`, `pgvector`, `sqlalchemy[asyncio]`, `alembic`, `celery`, `redis`, `authlib`, `pyjwt`, `jsonschema`, `httpx`, `pydantic-settings` | Domain-specific: DOI minting, ORCID, BagIt packaging, S3, OAI-PMH/DDI XML, embeddings storage. |

### Standards Implemented

DataCite Metadata Schema 4.x (canonical metadata model, DOI registration), Dublin Core (OAI-PMH baseline), W3C DCAT v2 + DCAT-AP (RDF export), Schema.org Dataset (JSON-LD for discovery), OAI-PMH v2.0 (metadata harvesting), RDA DMP Common Standard v1.1 (maDMP), BagIt RFC 8493 + OCFL v1.1 (preservation packaging), PREMIS v3.0 (preservation events), OAIS ISO 14721 (SIP/AIP/DIP lifecycle), OAuth 2.0 RFC 6749 / OIDC / ORCID OAuth (auth), ISO 8601 (timestamps), MCP (AI assistant tools).

### Project Structure

```
research-data-management/
├── pyproject.toml                # uv project + deps + ruff/mypy config
├── uv.lock
├── Dockerfile                    # api + worker shared image
├── docker-compose.yml            # api, worker, postgres, redis, minio
├── docker-compose.override.yml   # local dev (hot reload, exposed ports)
├── alembic.ini
├── .env.example
├── README.md
├── migrations/                   # Alembic migrations
│   └── versions/
├── src/
│   └── rdm/
│       ├── __init__.py
│       ├── main.py               # FastAPI app factory, router wiring
│       ├── config.py             # Pydantic Settings (env-driven)
│       ├── db.py                 # async engine, session, base
│       ├── celery_app.py         # Celery app + config
│       ├── deps.py               # FastAPI dependencies (db session, current user)
│       ├── models/               # SQLAlchemy ORM models
│       │   ├── institution.py
│       │   ├── user.py           # users, roles, user_roles
│       │   ├── dataset.py        # datasets, files, collections
│       │   ├── dmp.py            # data_management_plans
│       │   ├── preservation.py   # preservation_packages, preservation_events
│       │   ├── audit.py          # audit_log
│       │   └── schema_registry.py# metadata_schemas, institution_schemas
│       ├── schemas/              # Pydantic request/response models
│       │   ├── dataset.py
│       │   ├── datacite.py       # DataCite 4.x metadata Pydantic model
│       │   ├── dmp.py            # maDMP Pydantic model
│       │   └── common.py
│       ├── api/                  # FastAPI routers
│       │   ├── auth.py
│       │   ├── datasets.py
│       │   ├── files.py
│       │   ├── search.py
│       │   ├── collections.py
│       │   ├── dmp.py
│       │   ├── fair.py
│       │   ├── ai.py
│       │   ├── oai.py            # OAI-PMH endpoint
│       │   └── admin.py
│       ├── services/             # business logic (framework-agnostic)
│       │   ├── datasets.py
│       │   ├── versioning.py
│       │   ├── access_control.py # RBAC + dataset grants
│       │   ├── metadata.py       # JSON Schema validation, denormalisation
│       │   ├── search.py
│       │   ├── fair.py           # FAIR scoring engine
│       │   ├── dmp.py
│       │   ├── audit.py
│       │   └── exports.py        # DataCite XML, DCAT, Schema.org JSON-LD, Dublin Core
│       ├── integrations/         # external systems
│       │   ├── storage.py        # S3/MinIO adapter
│       │   ├── datacite.py       # DOI minting client
│       │   ├── orcid.py          # ORCID OAuth + record read/write
│       │   ├── oai_client.py     # OAI-PMH harvester
│       │   └── llm.py            # LLMClient interface + Anthropic impl
│       ├── ai/                   # AI-native feature logic + prompts
│       │   ├── metadata_gen.py
│       │   ├── dmp_assistant.py
│       │   ├── fair_remediation.py
│       │   ├── linkage.py        # embedding + similarity
│       │   └── prompts.py        # centralised prompt templates
│       ├── preservation/
│       │   ├── bagit_pkg.py
│       │   ├── ocfl.py
│       │   └── fixity.py
│       ├── tasks/                # Celery tasks
│       │   ├── doi.py
│       │   ├── fair.py
│       │   ├── preservation.py
│       │   ├── ai.py
│       │   └── harvest.py
│       ├── web/                  # server-rendered UI
│       │   ├── routes.py
│       │   └── templates/
│       └── mcp/                  # MCP server exposing RDM tools
│           └── server.py
├── tests/
│   ├── conftest.py               # fixtures: db, client, minio, mocks
│   ├── fixtures/                 # sample datasets, DataCite XML, maDMP JSON
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── scripts/
    ├── seed.py                   # seed institutions, roles, metadata schemas
    └── load_vocabularies.py      # resource types, licences (SPDX), schemas
```

The structure is grouped by concern (api / services / integrations / tasks), not by phase, so every phase adds files without restructuring.

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish the runnable application shell: configuration, database connectivity, migrations, containerisation, the test harness, and CI. After this phase the API starts, connects to Postgres/Redis/MinIO, serves a health check and an empty OpenAPI spec, and the full test/lint/type pipeline runs green. Nothing domain-specific exists yet, but every later phase plugs into this skeleton.

### Tasks

#### 1.1 — Project scaffolding, config, and tooling

**What**: Create the `uv` project, dependency set, Ruff/mypy config, and an environment-driven settings object.

**Design**:
- `pyproject.toml` declares dependencies (see Technology Decisions) and tool config: Ruff (line length 100, target py312), mypy (strict on `src/rdm`).
- `src/rdm/config.py` uses `pydantic-settings`:
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="RDM_")
    environment: Literal["dev", "test", "prod"] = "dev"
    database_url: str            # postgresql+asyncpg://...
    redis_url: str = "redis://localhost:6379/0"
    s3_endpoint_url: str | None = None    # set for MinIO
    s3_bucket: str = "rdm-data"
    s3_access_key: str
    s3_secret_key: str
    jwt_secret: str
    jwt_ttl_seconds: int = 3600
    datacite_repository_id: str | None = None
    datacite_password: str | None = None
    datacite_prefix: str | None = None    # e.g. "10.5281"
    datacite_test_mode: bool = True       # use api.test.datacite.org
    orcid_client_id: str | None = None
    orcid_client_secret: str | None = None
    orcid_sandbox: bool = True
    anthropic_api_key: str | None = None
    base_url: str = "http://localhost:8000"

@lru_cache
def get_settings() -> Settings: ...
```
- `.env.example` lists every variable with safe defaults.

**Testing**:
- `Unit: get_settings() with full env → Settings populated, datacite_test_mode True by default`
- `Unit: missing required RDM_DATABASE_URL → ValidationError naming database_url`
- `Unit: get_settings() is cached → same object identity on repeated calls`

#### 1.2 — Database engine, session, and base model

**What**: Async SQLAlchemy engine, session dependency, and a declarative base with shared mixins.

**Design**:
- `src/rdm/db.py`: `create_async_engine(settings.database_url)`, `async_sessionmaker`, and a FastAPI dependency `get_session() -> AsyncIterator[AsyncSession]`.
- `Base(DeclarativeBase)` with a `TimestampMixin` (`created_at`, `updated_at` as `TIMESTAMPTZ` server-defaulted to `now()`), and `UUIDPKMixin` (`id: Mapped[UUID]` default `gen_random_uuid()`).
- Register `pgvector` and `pg_trgm` extensions in the first migration.

**Testing**:
- `Integration (testcontainers Postgres): engine connects, SELECT 1 returns 1`
- `Integration: get_session yields a session and rolls back on exception`

#### 1.3 — Alembic setup and Docker Compose

**What**: Wire Alembic to the async engine and provide a Compose stack.

**Design**:
- `migrations/env.py` reads `settings.database_url`, imports `Base.metadata` for autogenerate, runs migrations in async mode.
- `docker-compose.yml` services: `postgres:16` (with init enabling `pgcrypto` for `gen_random_uuid`, `pg_trgm`, `vector`), `redis:7`, `minio` (console + API ports), `api` (uvicorn), `worker` (celery). `docker-compose.override.yml` mounts source and enables `--reload`.
- `Dockerfile` is a multi-stage build (uv install → slim runtime) used by both `api` and `worker` (entrypoint switches on `RDM_PROCESS=api|worker`).

**Testing**:
- `Integration: alembic upgrade head on empty DB → 0 then applies cleanly, alembic downgrade base reverses`
- `E2E (CI): docker compose up, GET /health → 200`

#### 1.4 — App factory, health check, OpenAPI

**What**: FastAPI app factory exposing `/health` and the auto-generated `/openapi.json`.

**Design**:
- `create_app() -> FastAPI` sets title, version, mounts routers (none yet), adds exception handlers returning RFC 7807 problem+json.
- `GET /health` → `{"status": "ok", "db": "ok", "redis": "ok"}` (checks each dependency, returns 503 if any down).
- Standard error envelope: `{"type", "title", "status", "detail", "instance"}`.

**Testing**:
- `Integration: GET /health with deps up → 200, all "ok"`
- `Integration: GET /health with redis down → 503, redis: "down"`
- `Unit: GET /openapi.json → valid OpenAPI 3.1 document (parses, has info.version)`

---

## Phase 2: Identity, Multi-Tenancy & Access Control

### Purpose
Implement the security and tenancy foundation every other resource depends on: institutions (tenants), users, roles with JSONB permissions, local authentication, JWT-based sessions/API tokens, and the RBAC enforcement layer. After this phase, users can authenticate, receive tokens, and the platform can answer "may this actor perform this action on this resource type within this institution?".

### Tasks

#### 2.1 — Institution, User, Role models and migration

**What**: ORM models and the first domain migration for `institutions`, `users`, `roles`, `user_roles` per Data Model Suggestion 3.

**Design**: Direct translation of the suggestion-3 DDL into SQLAlchemy models.
```python
class Institution(Base, UUIDPKMixin, TimestampMixin):
    __tablename__ = "institutions"
    name: Mapped[str]
    ror_id: Mapped[str | None]
    country_code: Mapped[str | None]   # CHAR(2)
    url: Mapped[str | None]
    settings: Mapped[dict] = mapped_column(JSONB, default=dict)

class User(Base, UUIDPKMixin, TimestampMixin):
    __tablename__ = "users"
    email: Mapped[str] = mapped_column(unique=True)
    display_name: Mapped[str]
    institution_id: Mapped[UUID | None] = mapped_column(ForeignKey("institutions.id"))
    profile: Mapped[dict] = mapped_column(JSONB, default=dict)  # given/family name, orcid, affiliations, auth_provider
    password_hash: Mapped[str | None]   # local auth only
    is_active: Mapped[bool] = mapped_column(default=True)
    last_login_at: Mapped[datetime | None]

class Role(Base, UUIDPKMixin, TimestampMixin):
    __tablename__ = "roles"
    institution_id: Mapped[UUID | None]
    name: Mapped[str]   # admin, curator, depositor, viewer
    permissions: Mapped[list] = mapped_column(JSONB, default=list)
    # [{"resource": "dataset", "actions": ["create","read","update","delete","publish"]}, ...]
```
- Migration creates the unique partial index on `ror_id`, GIN index on `users.profile->'orcid'`, and `roles(institution_id, name)` unique index.
- `scripts/seed.py` inserts four default roles per institution with canonical permission sets.

**Testing**:
- `Integration: insert institution + user → row present, settings defaults to {}`
- `Integration: two users with same email → IntegrityError`
- `Unit: default role seed → 'curator' has dataset publish action`

#### 2.2 — Local authentication and JWT issuance

**What**: `POST /auth/login` (email+password) and token issuance/verification.

**Design**:
- Passwords hashed with `argon2`. `services/auth.py` exposes `authenticate(email, password) -> User | None`.
- `POST /auth/login` → `{access_token, token_type: "bearer", expires_in}`. JWT claims: `sub` (user id), `inst` (institution id), `roles` (list of role names), `exp`, `iat`.
- `GET /auth/me` returns the current user profile.
- API tokens: `POST /auth/tokens` issues a long-lived token (stored hashed) for programmatic access; `Authorization: Bearer <token>` accepted on all endpoints.

**Testing**:
- `Integration: login with correct credentials → 200, decodable JWT with sub/roles`
- `Integration: login with wrong password → 401`
- `Integration: GET /auth/me with valid bearer → 200 user; with expired token → 401`

#### 2.3 — Current-user dependency and RBAC enforcement

**What**: FastAPI dependency that resolves the actor, plus a `require_permission` guard.

**Design**:
- `deps.py`: `get_current_user(token) -> User`, `get_current_institution() -> Institution`.
- `services/access_control.py`:
```python
def has_permission(user: User, resource: str, action: str, institution_id: UUID) -> bool
def require(user, resource, action, institution_id) -> None  # raises 403 ProblemDetail
```
- Permission resolution: union of all the user's roles' JSONB permission arrays, scoped to the user's institution (global roles where `institution_id IS NULL` always apply).
- Dataset-level grants (Phase 4) layer on top: `can_access_dataset(user, dataset, level)`.

**Testing**:
- `Unit: depositor role → has_permission(dataset, create) True, (dataset, publish) False`
- `Unit: action on other institution's resource → False`
- `Integration: protected endpoint without token → 401; with insufficient role → 403`

#### 2.4 — Audit log service

**What**: Append-only audit logging used by all mutating operations.

**Design**:
- `audit_log` table per suggestion 3 (`actor_id`, `action`, `resource_type`, `resource_id`, `changes` JSONB diff, `context` JSONB with IP/user-agent/api-client).
- `services/audit.py`: `record(session, actor, action, resource_type, resource_id, changes=None, context=None)`. Called within the same DB transaction as the mutation it records.
- Action naming convention: `<resource>.<verb>` e.g. `dataset.create`, `dataset.publish`, `file.upload`.

**Testing**:
- `Unit: record() builds row with correct action string and JSONB changes`
- `Integration: create dataset → audit_log has dataset.create with actor_id`
- `Integration: audit rows are never updated/deleted (service exposes no mutators)`

---

## Phase 3: Dataset & Metadata Core

### Purpose
The heart of the product. Implement the DataCite-aligned dataset entity with the hybrid relational+JSONB model, the metadata schema registry with JSON Schema validation, and full dataset CRUD with the draft lifecycle. After this phase a depositor can create a draft dataset, attach validated DataCite metadata, and the denormalised columns stay in sync for querying. This ships the core value proposition's metadata layer.

### Tasks

#### 3.1 — Dataset model, DataCite Pydantic schema, and migration

**What**: The `datasets` table and a Pydantic model of DataCite Metadata Schema 4.x.

**Design**:
- `datasets` table exactly per suggestion 3: relational columns (`doi`, `concept_doi`, `version_number`, `previous_version_id`, `title`, `status`, `resource_type`, `publication_year`, `licence_spdx`, `embargo_date`, `published_at`), `metadata` JSONB, `custom_fields` JSONB, `fair_score`, `fair_details` JSONB, `search_vector TSVECTOR`. Status CHECK constraint over `draft|in_review|published|embargoed|restricted|archived|retracted`.
- Indexes: relational btree indexes on institution/owner/doi/status/type/year/published; GIN `jsonb_path_ops` on `metadata` and `custom_fields`; GIN on `search_vector`. Install the `update_dataset_search_vector` trigger from suggestion 3.
- `schemas/datacite.py` — Pydantic v2 model `DataCiteMetadata` covering DataCite 4.x mandatory (titles, creators, publisher, publicationYear, resourceType) and recommended (subjects, contributors, dates, language, relatedIdentifiers, descriptions, geoLocations, fundingReferences, rights) properties, matching the JSONB shape documented in suggestion 3.

**Testing**:
- `Unit: DataCiteMetadata accepts the suggestion-3 example JSON; rejects missing 'titles' with field-named error`
- `Integration: insert dataset → search_vector populated by trigger from title`
- `Integration: query metadata @> creator-ORCID containment → returns the dataset (GIN index used)`

#### 3.2 — Metadata schema registry and validation service

**What**: `metadata_schemas` + `institution_schemas` tables and a runtime JSON Schema validator.

**Design**:
- Tables per suggestion 3. `scripts/load_vocabularies.py` loads `datacite-4.7`, `ddi-codebook`, `iso19115` JSON Schema documents and SPDX licence list.
- `services/metadata.py`:
```python
def validate_metadata(institution_id, metadata: dict, custom_fields: dict) -> list[ValidationError]
def denormalise(metadata: dict) -> DenormFields  # title, resource_type, publication_year, licence_spdx
```
- Validation runs every required active schema for the institution against the relevant JSONB (`applies_to = metadata|custom_fields`) using `jsonschema.Draft202012Validator`.
- Denormalisation extracts relational columns from the metadata JSONB so columns and JSONB never diverge — called on every write.

**Testing**:
- `Unit: valid DataCite metadata → [] errors`
- `Unit: institution requires ISO19115, custom_fields missing geo → error listing missing path`
- `Unit: denormalise(example) → title and resource_type match metadata`

#### 3.3 — Dataset CRUD and draft lifecycle

**What**: REST endpoints to create, read, update, list, and soft-delete draft datasets.

**Design**:
- `POST /datasets` (requires `dataset:create`): body `{metadata, custom_fields, collection_ids?}`; validates, denormalises, inserts as `draft`, records audit, returns 201 with the dataset.
- `GET /datasets/{id}` — access-checked; returns relational + JSONB metadata.
- `PUT /datasets/{id}` — only `draft`/`in_review`; re-validates and re-denormalises.
- `GET /datasets` — filter by status/type/owner/collection, paginated (`?page&size`, cursor optional), institution-scoped.
- `DELETE /datasets/{id}` — only `draft`; sets `status='archived'` is NOT used here (true draft delete removes the row); published datasets cannot be deleted (returns 409).
- Lifecycle state machine: `draft → in_review → published`; `published → embargoed/restricted`; `published → retracted`; any → `archived`. Transitions validated in `services/datasets.py`.

**Testing**:
- `Integration: POST valid dataset → 201, status draft, audit dataset.create`
- `Integration: POST invalid metadata → 422 with schema errors`
- `Integration: PUT a published dataset → 409 (immutable)`
- `Integration: GET /datasets?status=draft → only caller-visible drafts`
- `Unit: transition published→draft → InvalidTransition error`

---

## Phase 4: File Storage, Distributions & Dataset-Level Access

### Purpose
Add the data itself: S3/MinIO-backed file upload with checksums, the `files` (DCAT Distribution) entity, presigned download, and dataset-level access grants/requests for sensitive data. After this phase a dataset can hold real files with integrity guarantees, and access to restricted/embargoed datasets is governed.

### Tasks

#### 4.1 — Storage adapter

**What**: An S3-compatible storage abstraction usable with AWS S3 or MinIO.

**Design**:
- `integrations/storage.py`:
```python
class Storage:
    def presign_upload(key: str, content_type: str) -> PresignedPost
    def presign_download(key: str, expires: int) -> str
    def complete_multipart(...) -> None
    def head(key) -> ObjectInfo   # size, etag
    def delete(key) -> None
    def copy(src_key, dst_key) -> None  # used by versioning/preservation
```
- Key convention: `datasets/{dataset_id}/v{version}/{file_id}/{filename}`.
- Configured by `s3_endpoint_url` (None → AWS, set → MinIO).

**Testing**:
- `Integration (testcontainers MinIO): presign_upload then PUT bytes → head returns correct size`
- `Integration: presign_download → GET returns the bytes`
- `Unit: key builder produces expected path for given ids`

#### 4.2 — Files model and upload flow

**What**: `files` table and the presigned-upload + finalize flow.

**Design**:
- `files` table per suggestion 3 (`storage_key`, `media_type`, `byte_size`, `checksums` JSONB `{md5, sha256}`, `is_primary`, `metadata` JSONB, `sort_order`).
- Flow: `POST /datasets/{id}/files/initiate` → returns presigned upload + `file_id`; client uploads directly to storage; `POST /datasets/{id}/files/{file_id}/complete` → server `head`s the object, enqueues a checksum task (Phase 8 worker; synchronous fallback for small files computing sha256), stores the row, records `file.upload`.
- `GET /datasets/{id}/files` lists; `DELETE` allowed only on draft datasets.

**Testing**:
- `Integration: initiate→upload→complete → file row with sha256 checksum and byte_size`
- `Integration: upload to published dataset's files → 409`
- `Unit: checksum mismatch between declared and computed → 422`

#### 4.3 — Dataset-level access grants and requests

**What**: Fine-grained access beyond RBAC for embargoed/restricted datasets.

**Design**:
- Introduce `dataset_access_grants` (grantee, `access_level` view/download/edit/admin, `expires_at`) and `access_requests` (requester, justification, status pending/approved/denied/expired) tables — adopted from Suggestion 1's access model since Suggestion 3 leaves dataset-level grants to the application layer.
- `services/access_control.can_access_dataset(user, dataset, level)`: public published → anyone may view/download; embargoed → owner+grantees until `embargo_date`; restricted → owner+grantees only.
- `POST /datasets/{id}/access-requests`, `POST /datasets/{id}/access-requests/{rid}/approve` (curator), grant creation on approval.

**Testing**:
- `Unit: embargoed dataset before embargo_date, non-grantee → can_access False`
- `Unit: restricted dataset with active grant → can_access download True; expired grant → False`
- `Integration: request access → approve → grantee can now presign download`

---

## Phase 5: DOI Minting & Dataset Versioning

### Purpose
Make datasets citable and immutably versioned — the two must-have capabilities that distinguish a repository from a file share. Integrate DataCite to mint DOIs (concept DOI + per-version DOI) on publish, and implement copy-on-write versioning so published datasets are immutable while new versions reuse a stable concept DOI.

### Tasks

#### 5.1 — DataCite client

**What**: A DOI minting/registration client implementing the DataCite REST (JSON:API) interface.

**Design**:
- `integrations/datacite.py` wraps the `datacite` library / httpx:
```python
class DataCiteClient:
    def reserve_doi(prefix) -> str                 # draft DOI
    def register(doi, datacite_xml, url) -> None    # findable state
    def update_metadata(doi, datacite_xml) -> None
    def get(doi) -> dict
```
- Uses `datacite_test_mode` to target `api.test.datacite.org`; HTTP Basic auth from settings.
- `services/exports.to_datacite_xml(metadata)` serialises the JSONB metadata to DataCite 4.x XML (schema-valid).

**Testing**:
- `Unit: to_datacite_xml(example) → validates against DataCite 4.x XSD`
- `Integration (respx-mocked DataCite): reserve_doi → returns prefixed DOI; register → PUT body contains the XML`
- `Integration (mocked): DataCite 422 → DataCiteError surfaced, not swallowed`

#### 5.2 — Publish flow with DOI minting

**What**: `POST /datasets/{id}/publish` transitions a draft to published and mints/registers its DOI.

**Design**:
- Preconditions: metadata passes validation, at least one file, required FAIR-relevant fields present. On first publish: reserve concept DOI (`concept_doi`) and version DOI (`doi`), register both pointing to the dataset landing URL (`{base_url}/datasets/{id}`), set `status='published'`, `published_at`, write `publicationYear`.
- DOI registration enqueued as a Celery task with retry (DataCite can be slow/rate-limited); dataset enters `published` immediately with DOI `reserved`, flips to `findable` on task success.
- Records `dataset.publish` audit and a PREMIS-style `ingestion` event placeholder (Phase 7).

**Testing**:
- `Integration (mocked DataCite): publish valid draft → 200, doi + concept_doi set, status published`
- `Integration: publish draft with no files → 409`
- `Integration: DOI task failure → dataset stays published, doi state 'reserved', task retried`

#### 5.3 — Versioning

**What**: Create a new version of a published dataset.

**Design**:
- `POST /datasets/{id}/versions`: creates a new `datasets` row with `version_number+1`, `previous_version_id` set, same `concept_doi`, fresh per-version `doi` (minted on its publish), copies metadata/custom_fields and file references (storage copy-on-write via `Storage.copy` into `v{n}` prefix), status `draft`. The previous version remains immutable and published.
- `GET /datasets/{id}/versions` lists the version chain via `previous_version_id` / `concept_doi`.
- Landing page resolves concept DOI to the latest published version.

**Testing**:
- `Integration: version a published dataset → new draft v2, same concept_doi, distinct doi after publish`
- `Integration: original v1 remains published and unedited`
- `Unit: version chain assembly orders v1→v2→v3 correctly`

---

## Phase 6: Search, Discovery & Metadata Exports

### Purpose
Make datasets findable — by humans (full-text + faceted search), by search engines (Schema.org JSON-LD), and by other repositories (OAI-PMH, DCAT). This delivers the "Findable" and "Interoperable" pillars of FAIR at the platform level and the public discovery surface.

### Tasks

#### 6.1 — Full-text & faceted search

**What**: `GET /search` over published datasets using Postgres FTS.

**Design**:
- Query the `search_vector` with `websearch_to_tsquery`, rank with `ts_rank`. Facets computed via aggregate queries on relational columns: `resource_type`, `publication_year`, `licence_spdx`, `institution_id`, plus subject (from `metadata->'subjects'`).
- Params: `?q=&type=&year=&licence=&subject=&page=&size=&sort=relevance|newest`.
- Response includes `results[]`, `total`, and `facets{field: [{value, count}]}`.
- Only `published` (non-embargoed/restricted) datasets are returned to anonymous callers; authenticated callers also see their accessible restricted datasets.

**Testing**:
- `Integration: seed 3 datasets, q matching 2 → 2 results, correct facet counts`
- `Integration: embargoed dataset excluded from anonymous search`
- `Unit: query builder escapes special tsquery characters`

#### 6.2 — Metadata exports (Schema.org, DCAT, Dublin Core, DataCite)

**What**: Serialise dataset metadata into the four standard wire formats.

**Design**:
- `services/exports.py`: `to_schema_org_jsonld`, `to_dcat_rdf` (Turtle + JSON-LD, DCAT-AP profile), `to_dublin_core_xml` (OAI_DC), `to_datacite_xml`.
- `GET /datasets/{id}/export?format=schema.org|dcat|oai_dc|datacite` content-negotiated.
- Public dataset landing pages embed Schema.org `Dataset` JSON-LD in a `<script type="application/ld+json">` block (consumed by Google Dataset Search).

**Testing**:
- `Unit: to_schema_org_jsonld(example) → valid Dataset with name, creator, distribution, license`
- `Unit: to_dublin_core_xml → 15-element OAI_DC, parses with lxml`
- `Fixture: round-trip DataCite XML → re-parse yields same titles/creators`

#### 6.3 — OAI-PMH provider endpoint

**What**: An OAI-PMH v2.0 endpoint so other repositories can harvest metadata.

**Design**:
- `api/oai.py` implements the six verbs: `Identify`, `ListMetadataFormats`, `ListSets`, `ListIdentifiers`, `ListRecords`, `GetRecord`. Mandatory `oai_dc` format (Dublin Core); also offer `datacite`. Resumption tokens for paging. Sets map to collections.
- XML responses built with `lxml`, conforming to the OAI-PMH 2.0 schema.

**Testing**:
- `Integration: ?verb=Identify → valid OAI Identify XML with repositoryName`
- `Integration: ?verb=ListRecords&metadataPrefix=oai_dc → published datasets as OAI_DC records`
- `Integration: ?verb=GetRecord unknown id → idDoesNotExist error element`

---

## Phase 7: Preservation — BagIt, OCFL, PREMIS & OAIS Packages

### Purpose
Deliver the long-term preservation guarantees that separate this platform from free file shares. Implement OAIS information packages (SIP/AIP/DIP), BagIt export, OCFL storage layout for versioned archival, PREMIS preservation events, and periodic fixity (checksum) verification.

### Tasks

#### 7.1 — Preservation package & event models

**What**: `preservation_packages` and `preservation_events` tables per suggestion 3.

**Design**:
- `preservation_packages` (`package_type` SIP/AIP/DIP, `status`, `storage_path`, `manifest` JSONB = OCFL inventory, `byte_size`, `checksum_sha256`).
- `preservation_events` (`event_type` PREMIS, `outcome` success/failure/warning, `details` JSONB with `premis_agent`, `premis_linking_objects`, `duration_ms`).
- `services` helper `record_preservation_event(...)` mirrors PREMIS Event entity fields.

**Testing**:
- `Integration: create SIP package → row with manifest JSONB`
- `Unit: record_preservation_event builds PREMIS-shaped details`

#### 7.2 — BagIt export

**What**: Export a dataset as a BagIt bag (RFC 8493).

**Design**:
- `preservation/bagit_pkg.py` uses the `bagit` library: stream files from storage into a bag with `bag-info.txt` (External-Identifier = DOI, Source-Organization = institution), `manifest-sha256.txt`, `tagmanifest-sha256.txt`. Output zipped to storage under `exports/`.
- `POST /datasets/{id}/export/bagit` enqueues a Celery task; `GET` returns a presigned download when ready.

**Testing**:
- `Integration: export bag → bagit.Bag(path).is_valid() True`
- `Unit: bag-info contains DOI and dataset title`

#### 7.3 — OCFL archival storage & SIP→AIP

**What**: On publish, create an OCFL object so each version is preservation-grade and reconstructable.

**Design**:
- `preservation/ocfl.py` writes an OCFL v1.1 object layout (`inventory.json` with `digestAlgorithm: sha256`, `head`, `versions{}`) into the archive storage root; the inventory is also stored in `preservation_packages.manifest`. Each dataset version → an OCFL version (`v1`, `v2`...).
- Triggered by a Celery task after publish; records PREMIS `ingestion` and writes the AIP package.

**Testing**:
- `Integration: publish → OCFL inventory.json valid, head=v1, state lists files with digests`
- `Integration: publish v2 → inventory head=v2, v1 state preserved`

#### 7.4 — Fixity verification

**What**: Scheduled checksum verification of preserved files.

**Design**:
- `preservation/fixity.py` re-reads stored objects, recomputes sha256, compares to recorded `files.checksums.sha256`/OCFL inventory; writes a `fixity check` PREMIS event (`success`/`failure`). Scheduled via Celery beat (e.g. monthly per dataset).
- `GET /datasets/{id}/preservation` surfaces package status + last fixity result.

**Testing**:
- `Integration: unmodified file → fixity event success`
- `Integration: corrupt the stored object → fixity event failure, alert flagged`

---

## Phase 8: Async Workers & ORCID Integration

### Purpose
Stand up the Celery worker formally as the home for all long-running/rate-limited work (DOI, preservation, fixity, FAIR, AI, harvest), and add ORCID — the must-have researcher identity integration — via three-legged OAuth so deposits are attributed to authenticated ORCID iDs and can be pushed to ORCID records.

### Tasks

#### 8.1 — Celery app, task plumbing, and beat schedule

**What**: Configure Celery and migrate the earlier inline-enqueued operations onto it.

**Design**:
- `celery_app.py`: Redis broker/result backend, task routes (queues: `doi`, `preservation`, `ai`, `harvest`), retry policy (exponential backoff, max 5) for external-API tasks. Beat schedule: fixity sweep, embargo-lift sweep (auto-publish embargoed datasets past `embargo_date`), preservation health.
- Tasks gain idempotency keys (e.g. don't re-mint a DOI that already exists).

**Testing**:
- `Integration (testcontainers Redis): enqueue a task → executes, result retrievable`
- `Unit: DOI task with already-minted dataset → no-op (idempotent)`
- `Integration: embargo sweep → dataset past embargo_date flips to published`

#### 8.2 — ORCID OAuth login & linking

**What**: Three-legged ORCID OAuth for sign-in and account linking.

**Design**:
- `integrations/orcid.py` (Authlib): `/authenticate` scope for login, `/read-limited` + `/activities/update` for record access. `orcid_sandbox` toggles sandbox vs production.
- `GET /auth/orcid/login` → redirect; `GET /auth/orcid/callback` → exchange code, fetch ORCID iD + name, find-or-create `User` with `profile.orcid` and `auth_provider='orcid'`, issue platform JWT.
- `POST /auth/orcid/link` links ORCID to an existing logged-in account.

**Testing**:
- `Integration (mocked ORCID): callback with valid code → user created with profile.orcid, JWT issued`
- `Integration (mocked): existing user same ORCID → reused, not duplicated`
- `Unit: state parameter mismatch → 400 (CSRF guard)`

#### 8.3 — Push deposits to ORCID records

**What**: After publish, optionally add the dataset as a work on the depositor's ORCID record.

**Design**:
- Celery task using the stored `/activities/update` token to POST a `work` (type `data-set`, external-id = DOI) to the creator's ORCID record. Opt-in per user (`profile.orcid_autopush`).
- Records audit `orcid.work_pushed`.

**Testing**:
- `Integration (mocked ORCID): publish with autopush on → POST work containing the DOI`
- `Integration (mocked): ORCID token expired → task records failure, surfaces re-auth prompt`

---

## Phase 9: FAIR Assessment Engine

### Purpose
Embed automated FAIR scoring directly into deposit and curation — a key differentiator versus standalone tools like F-UJI. Score every dataset against the FAIRsFAIR metrics (Findable/Accessible/Interoperable/Reusable), persist results, and surface them with the AI remediation guidance wired in Phase 10.

### Tasks

#### 9.1 — FAIR scoring engine

**What**: A rules-based FAIR assessor producing a 0–100 composite and four sub-scores.

**Design**:
- `services/fair.py` evaluates metric checks mapped from FAIRsFAIR, e.g.:
  - Findable: has DOI; has rich metadata (creators, subjects, description); is search-indexed; metadata includes the identifier.
  - Accessible: metadata retrievable via standard protocol (OAI-PMH/landing page); access conditions stated; metadata persists even if data restricted.
  - Interoperable: uses DataCite/DCAT vocab; subjects use a controlled scheme; related identifiers present.
  - Reusable: has a clear licence (SPDX), provenance (dates, contributors), community/discipline metadata (custom_fields), funding references.
- Each check returns pass/partial/fail with weight; aggregate to sub-scores then composite. Result persisted to `datasets.fair_score` and `fair_details` JSONB (per-metric breakdown + `recommendations` placeholder).
- Returns structured `FairResult` with per-check rationale.

**Testing**:
- `Unit: fully-described licensed dataset with DOI → score ≥ 80, all sub-scores populated`
- `Unit: bare draft (no licence, no subjects) → low reusable/findable, specific failed checks`
- `Unit: each check is independently unit-tested with minimal fixtures`

#### 9.2 — FAIR API and triggering

**What**: Endpoints and automatic assessment on publish/update.

**Design**:
- `POST /datasets/{id}/fair` runs assessment now; `GET /datasets/{id}/fair` returns latest. Assessment auto-enqueued on publish and metadata update (debounced).
- `fair_details.assessed_at` timestamped; history kept by appending to a `fair_assessments` table (adopted from Suggestion 1) for trend tracking.

**Testing**:
- `Integration: publish → FAIR task runs, fair_score set`
- `Integration: GET /fair → latest breakdown with sub-scores and check list`
- `Integration: re-assess after adding licence → reusable score increases`

---

## Phase 10: AI-Native Features

### Purpose
Deliver the differentiating AI capabilities that reduce the manual burden limiting RDM adoption: automated metadata generation from uploaded files, an intelligent funder-compliant DMP drafting assistant, FAIR remediation guidance, and cross-repository dataset linkage by semantic similarity. All LLM access is centralised, prompt-cached, and provider-abstracted.

### Tasks

#### 10.1 — LLM client abstraction

**What**: A single internal interface for all LLM calls with centralised prompts and caching.

**Design**:
- `integrations/llm.py`:
```python
class LLMClient(Protocol):
    async def complete(system: str, user: str, schema: dict | None = None) -> dict | str
    async def embed(texts: list[str]) -> list[list[float]]
class AnthropicLLM(LLMClient): ...   # uses Claude, prompt caching on the system block
```
- `ai/prompts.py` holds every system/user template as constants. Structured outputs requested via JSON schema; responses validated with Pydantic before use.

**Testing**:
- `Unit (mocked SDK): complete() returns parsed JSON matching schema`
- `Unit: malformed LLM JSON → one repair retry, then LLMError`

#### 10.2 — Automated metadata generation

**What**: Analyse uploaded files and suggest DataCite metadata fields.

**Design**:
- `ai/metadata_gen.py`: extracts signals (filenames, CSV headers/sample rows, README text, PDF abstract) and prompts the LLM to propose `title`, `description`, `subjects` (with scheme), `resourceType`, `keywords`, and discipline `custom_fields`. Output validated against `DataCiteMetadata` (partial). Returns suggestions with confidence; never auto-applies — user reviews.
- `POST /datasets/{id}/ai/suggest-metadata` → suggestions; UI pre-fills the deposit form.

**Testing**:
- `Integration (mocked LLM): CSV with climate columns → suggests Glaciology/Climate subjects, Dataset type`
- `Unit: suggestions failing DataCite validation are dropped with a warning`

#### 10.3 — Intelligent DMP drafting assistant

**What**: Generate a funder-compliant maDMP from a short project description.

**Design**:
- `data_management_plans` table per suggestion 3 (`plan_data` JSONB = full RDA DMP Common Standard document, `funder_template`, `status`, `linked_dataset_ids`). `schemas/dmp.py` Pydantic model of maDMP v1.1.
- `ai/dmp_assistant.py`: given project title/abstract/funder, prompts the LLM to draft a maDMP populating contact, project, funding, dataset entries, distributions (data_access, formats, host), preservation and sharing timelines per the selected funder template (NSF/NIH/Horizon Europe). Output validated against the maDMP schema.
- Endpoints: `POST /dmps` (manual), `POST /dmps/ai/draft` (assisted), `GET/PUT /dmps/{id}`, `GET /dmps/{id}/export` (maDMP JSON).

**Testing**:
- `Integration (mocked LLM): draft with NIH template → maDMP validates, contains dataset + distribution objects`
- `Unit: maDMP export → re-imports losslessly (round-trip)`
- `Integration: link a deposited dataset → appears in linked_dataset_ids`

#### 10.4 — FAIR remediation guidance

**What**: Turn FAIR check failures into specific, actionable recommendations.

**Design**:
- `ai/fair_remediation.py` takes the Phase 9 `FairResult` failed/partial checks and prompts the LLM for concrete fixes ("add a CC-BY-4.0 licence", "link to the journal article via relatedIdentifier IsSupplementTo", "add geolocation"). Stored in `fair_details.recommendations`.

**Testing**:
- `Unit (mocked LLM): failed licence check → recommendation mentions adding an SPDX licence`
- `Integration: GET /fair → recommendations array populated after assessment`

#### 10.5 — Cross-repository dataset linkage

**What**: Suggest related datasets within the platform and across external repositories using embeddings.

**Design**:
- Add a `pgvector` `embedding vector(1536)` column to `datasets` (or a sidecar table); populate via `LLMClient.embed` over title+description+subjects on publish (Celery task).
- `ai/linkage.py`: nearest-neighbour search (cosine) over local datasets; optionally query Zenodo/Dataverse/Figshare public search APIs and embed their results to propose `relatedIdentifiers` (`IsSupplementTo`/`IsVariantFormOf`/`IsPartOf`).
- `GET /datasets/{id}/related` → ranked suggestions; curator can accept a link, writing it into `metadata.relatedIdentifiers`.

**Testing**:
- `Integration: two similar datasets → each appears in the other's related list above a threshold`
- `Integration (mocked external API): external match surfaced with source repository and DOI`
- `Unit: accepting a suggestion writes a relatedIdentifier with correct relationType`

---

## Phase 11: Web UI & Public Landing Pages

### Purpose
Provide the human interface the primary personas (data librarians, PIs) actually use: deposit wizard, search/browse, dataset landing pages with embedded Schema.org markup, curation dashboard, and DMP editor. Server-rendered with HTMX for interactivity.

### Tasks

#### 11.1 — Public discovery UI

**What**: Home, search/browse, and dataset landing pages.

**Design**:
- `web/templates/`: `search.html` (HTMX-driven faceted results hitting `/search`), `dataset.html` landing page rendering metadata, files (with presigned download), DOI/citation block, FAIR badge, and an embedded Schema.org JSON-LD `<script>`. Tailwind for styling.
- Citation formatted from DataCite metadata (APA-style) with a "Cite" copy button.

**Testing**:
- `E2E (httpx + html parse): landing page → contains DOI, JSON-LD Dataset block, file download links`
- `E2E: search page HTMX request → returns result fragment with facets`

#### 11.2 — Authenticated deposit & curation

**What**: Deposit wizard, "my datasets", and curator review queue.

**Design**:
- Deposit wizard steps: upload files → AI metadata suggestion (Phase 10) → review/edit DataCite form → review FAIR pre-check → submit/publish. HTMX for upload progress and inline validation.
- Curation dashboard: `in_review` queue, approve/publish actions, access-request review.
- DMP editor backed by Phase 10 endpoints with the AI draft button.

**Testing**:
- `E2E: full deposit flow (login → upload → metadata → publish) → dataset published with DOI`
- `E2E: curator approves an in_review dataset → status published`

---

## Phase 12: REST API Hardening, MCP Server & Deployment

### Purpose
Finalise the platform for integration and production: a stable, documented, versioned REST API; an MCP server exposing RDM tools to AI assistants (a stated AI-native opportunity); rate limiting; GDPR data-handling endpoints; and production deployment artefacts.

### Tasks

#### 12.1 — API versioning, rate limiting & OpenAPI polish

**What**: Stabilise the public API surface.

**Design**:
- Mount all routers under `/api/v1`. Per-client rate limiting (Redis token bucket; ~1 req/s default echoing Figshare guidance, higher for authenticated). Consistent pagination, RFC 7807 errors, and curated OpenAPI tags/descriptions so the generated `/openapi.json` is client-generation-ready.

**Testing**:
- `Integration: exceed rate limit → 429 with Retry-After`
- `Unit: OpenAPI spec → every endpoint tagged and documented, no untyped responses`

#### 12.2 — MCP server

**What**: Expose dataset tools to LLM-powered research workflows.

**Design**:
- `mcp/server.py` implements MCP tools from standards.md: `search_datasets`, `get_dataset_metadata`, `mint_doi`, `score_fair_compliance`, `generate_dmp_draft`. Each tool wraps an existing service; auth via API token.

**Testing**:
- `Integration: MCP search_datasets tool → returns published datasets matching query`
- `Integration: score_fair_compliance tool → returns FAIR breakdown for a dataset id`

#### 12.3 — GDPR & compliance endpoints

**What**: Data subject access/erasure and DPIA-supporting features.

**Design**:
- `GET /api/v1/me/export` (data subject access — all data tied to the user), `DELETE /api/v1/me` (erasure with published-DOI tombstoning rather than hard delete, preserving citation integrity per OAIS). Sensitive-data flag drives extra access logging.

**Testing**:
- `Integration: erasure request → personal profile anonymised, published datasets tombstoned not deleted`
- `Integration: data export → JSON bundle of the user's datasets, DMPs, grants`

#### 12.4 — Production deployment

**What**: Production-ready containers and ops docs.

**Design**:
- Production Compose / k8s manifests, gunicorn+uvicorn workers, Postgres backups, MinIO/S3 lifecycle policies for archive tier, structured JSON logging, Prometheus metrics, healthchecks. README deployment guide for both self-hosted (Compose) and SaaS (k8s) modes.

**Testing**:
- `E2E (CI): production compose up → health green, deposit→publish smoke test passes`
- `Smoke: Alembic migrations apply on a fresh production DB`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton        ─── required by everything
    │
Phase 2: Identity, Tenancy, RBAC      ─── requires 1
    │
Phase 3: Dataset & Metadata Core      ─── requires 2   (CORE VALUE — metadata)
    │
Phase 4: Files, Storage & Access      ─── requires 3   (CORE VALUE — data)
    │
Phase 5: DOI Minting & Versioning     ─── requires 4   (CORE VALUE — citable, versioned)
    │
    ├── Phase 6: Search, Discovery, Exports ─── requires 5 ── can parallel with 7
    ├── Phase 7: Preservation (BagIt/OCFL)  ─── requires 5 ── can parallel with 6
    │
Phase 8: Async Workers & ORCID        ─── requires 5 (formalises queue used by 5/7); ORCID parallel-able after 2
    │
Phase 9: FAIR Assessment Engine       ─── requires 3,5,6
    │
Phase 10: AI-Native Features          ─── requires 3,4,9 (10.4 needs 9; 10.5 needs 6)
    │
Phase 11: Web UI & Landing Pages      ─── requires 3,4,5,6,10 (deposit wizard uses 10.2)
    │
Phase 12: API Hardening, MCP, Deploy  ─── requires all
```

**Parallelism opportunities:**
- Phases 6 and 7 can be developed concurrently once Phase 5 is complete.
- ORCID OAuth (8.2/8.3) can be built any time after Phase 2; only the Celery formalisation (8.1) depends on 5/7.
- Within Phase 10, the four AI features (10.2 metadata-gen, 10.3 DMP, 10.4 remediation, 10.5 linkage) are independent of each other once 10.1 lands.
- The Web UI (Phase 11) sub-tasks 11.1 (public) and 11.2 (authenticated) can proceed in parallel.

**MVP cut line:** Phases 1–6 constitute the must-have MVP (versioning, DOI, FAIR metadata, storage, search, access control, audit, ORCID-ready auth). Phases 7–10 are the should-have differentiators (preservation, FAIR scoring, DMP, AI). Phases 11–12 complete the product for production and integration.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented and wired into the app/worker.
2. All unit and mocked-integration tests for the phase pass; real-dependency integration tests (testcontainers Postgres/Redis/MinIO) pass in CI.
3. `ruff check` and `ruff format --check` pass with no errors.
4. `mypy src/rdm` passes (strict).
5. `docker compose build` succeeds and `docker compose up` brings the stack to a healthy state.
6. The phase's feature works end-to-end against the running stack (manual or E2E test demonstrated).
7. New configuration options added to `Settings` and documented in `.env.example`.
8. New API endpoints appear in the auto-generated `/openapi.json` with tags and typed request/response models.
9. Alembic migration created, applies cleanly on a fresh DB, and reverses with `downgrade`.
10. New external-API integrations have a respx-mocked test and gracefully handle upstream failure (retry/error surfaced, never silently swallowed).
11. Mutating operations write an `audit_log` entry; preservation actions write a PREMIS `preservation_events` entry where applicable.
```
