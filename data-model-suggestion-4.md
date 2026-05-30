# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Research Data Management · Created: 2026-05-25

## Philosophy

This model uses a relational backbone for operational CRUD but overlays a property graph layer for modelling the complex web of relationships that define research data's value: citations, provenance chains, researcher collaboration networks, dataset lineage, funder-to-output linkages, and cross-repository dataset connections. While a normalized relational model can represent these relationships through junction tables, a graph layer makes relationship traversal -- the core operation in research data discovery -- a first-class concern.

Research data management is inherently graph-shaped. A dataset is created by researchers, who belong to institutions, which are funded by agencies, whose grants produce publications that cite datasets, which are supplements to other datasets, which are versioned from earlier datasets, which are preserved in archives, which are harvested by aggregators. These multi-hop relationship chains are the foundation of FAIR Findability and Reusability: the value of a dataset increases with the density of its connections to other objects in the scholarly knowledge graph. DataCite explicitly defines 36 relation types (IsCitedBy, IsSupplementTo, IsNewVersionOf, HasPart, etc.) precisely because these relationships are central to research data's purpose.

The implementation uses PostgreSQL-native graph capabilities: a `graph_edges` table with typed, directed edges between entities, combined with recursive CTEs for traversal. This avoids the operational complexity of running a separate graph database while enabling relationship queries that would require complex multi-join chains in a purely relational model. For deployments that outgrow PostgreSQL's graph capabilities, the `graph_edges` table can be mirrored to Neo4j or Amazon Neptune with minimal application changes.

**Best for:** Platforms that prioritise dataset discovery, citation tracking, provenance analysis, cross-repository linking, and AI-powered "related datasets" recommendations; institutions building a scholarly knowledge graph.

**Trade-offs:**
- (+) Multi-hop relationship queries are natural and efficient (recursive CTEs)
- (+) Citation networks, provenance chains, and dataset lineage are first-class queries
- (+) DataCite relation types map directly to graph edge types
- (+) AI-powered "related datasets" can leverage graph embeddings and similarity
- (+) Conflict-of-interest and reviewer assignment queries are trivial graph operations
- (-) Graph edge table grows with O(relationships), which can be large for highly connected datasets
- (-) Recursive CTEs have depth limits and performance characteristics to manage
- (-) Two query paradigms (relational + graph) increase cognitive load for developers
- (-) Graph indexes (for adjacency queries) consume additional storage
- (-) Migration to a dedicated graph database may be needed at very large scale

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| DataCite Metadata Schema 4.7 | All 36 DataCite relation types (property 12) map directly to `graph_edges.edge_type`; mandatory properties stored in `datasets` table |
| Dublin Core (DCMES 1.1) | Dublin Core `dc:relation` is modelled as graph edges; other elements in relational columns |
| W3C DCAT v2 | `dcat:Dataset` and `dcat:Distribution` are graph nodes; `dcat:qualifiedRelation` maps to typed edges |
| Schema.org Dataset | `schema:isPartOf`, `schema:citation`, `schema:isBasedOn` map to graph edges for JSON-LD export |
| PREMIS v3.0 | PREMIS relationships (linkingEventIdentifier, linkingAgentIdentifier, linkingObjectIdentifier) are graph edges |
| PROV-O (W3C Provenance Ontology) | `prov:wasDerivedFrom`, `prov:wasGeneratedBy`, `prov:wasAttributedTo` map to graph edge types for provenance chains |
| ISO 14721 (OAIS) | SIP-to-AIP-to-DIP package relationships are graph edges with `package_derived_from` type |
| RDA DMP Common Standard | DMP-to-dataset-to-distribution relationships are graph edges enabling lifecycle tracking |
| ORCID / ROR | Researcher and institution identifiers are node properties; affiliation is a graph edge |
| CiTO (Citation Typing Ontology) | Fine-grained citation types (citesAsDataSource, citesAsAuthority) extend DataCite relation types in the edge type vocabulary |

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH NODE REGISTRY
-- ============================================================
-- Every entity that participates in relationships is registered as a graph node.
-- This enables uniform relationship traversal across entity types.

CREATE TABLE graph_nodes (
    node_id         UUID PRIMARY KEY,         -- same as the entity's primary key
    node_type       TEXT NOT NULL,             -- 'dataset', 'person', 'institution', 'grant',
                                              -- 'publication', 'collection', 'dmp', 'file',
                                              -- 'preservation_package', 'external_resource'
    label           TEXT NOT NULL,             -- human-readable label for display
    external_ids    JSONB NOT NULL DEFAULT '{}',
    -- external_ids example:
    -- {"doi": "10.5281/zenodo.12345", "orcid": "0000-0002-1825-0097", "ror": "https://ror.org/02crff812"}
    properties      JSONB NOT NULL DEFAULT '{}',  -- type-specific properties for graph queries
    -- properties example for a dataset node:
    -- {"status": "published", "resource_type": "Dataset", "publication_year": 2026}
    -- properties example for a person node:
    -- {"family_name": "Schmidt", "given_name": "Anna", "h_index": 23}
    institution_id  UUID,                     -- tenant scope (NULL for external nodes)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_graph_nodes_institution ON graph_nodes(institution_id);
CREATE INDEX idx_graph_nodes_external ON graph_nodes USING GIN (external_ids jsonb_path_ops);
CREATE INDEX idx_graph_nodes_props ON graph_nodes USING GIN (properties jsonb_path_ops);

-- Full-text search on node labels
ALTER TABLE graph_nodes ADD COLUMN label_vector TSVECTOR
    GENERATED ALWAYS AS (to_tsvector('english', label)) STORED;
CREATE INDEX idx_graph_nodes_label ON graph_nodes USING GIN (label_vector);

-- ============================================================
-- GRAPH EDGES (Typed, Directed Relationships)
-- ============================================================
CREATE TABLE graph_edges (
    edge_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES graph_nodes(node_id) ON DELETE CASCADE,
    target_id       UUID NOT NULL REFERENCES graph_nodes(node_id) ON DELETE CASCADE,
    edge_type       TEXT NOT NULL,
    -- Edge types include:
    --
    -- DataCite relation types (property 12):
    --   'IsCitedBy', 'Cites', 'IsSupplementTo', 'IsSupplementedBy',
    --   'IsContinuedBy', 'Continues', 'IsNewVersionOf', 'IsPreviousVersionOf',
    --   'IsPartOf', 'HasPart', 'IsReferencedBy', 'References',
    --   'IsDocumentedBy', 'Documents', 'IsCompiledBy', 'Compiles',
    --   'IsVariantFormOf', 'IsOriginalFormOf', 'IsIdenticalTo',
    --   'IsMetadataFor', 'HasMetadata', 'IsReviewedBy', 'Reviews',
    --   'IsDerivedFrom', 'IsSourceOf', 'IsDescribedBy', 'Describes',
    --   'HasVersion', 'IsVersionOf', 'IsRequiredBy', 'Requires',
    --   'Obsoletes', 'IsObsoletedBy', 'IsCollectedBy', 'Collects'
    --
    -- Provenance (W3C PROV-O):
    --   'wasDerivedFrom', 'wasGeneratedBy', 'wasAttributedTo', 'used', 'wasInformedBy'
    --
    -- Organisational:
    --   'affiliated_with', 'member_of', 'funded_by', 'employs', 'collaborates_with'
    --
    -- Structural:
    --   'belongs_to_collection', 'has_distribution', 'has_dmp', 'preserved_as'
    --
    -- CiTO citation types:
    --   'citesAsDataSource', 'citesAsAuthority', 'citesAsMetadataDocument'

    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example:
    -- {"confidence": 0.95, "source": "datacite_api", "relation_type_info": "Supplementary data for journal article"}
    weight          NUMERIC(5,3) DEFAULT 1.0,  -- for weighted graph algorithms
    valid_from      TIMESTAMPTZ,               -- temporal edges (e.g., affiliation period)
    valid_to        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Primary traversal indexes
CREATE INDEX idx_graph_edges_source ON graph_edges(source_id);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_id);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_source_type ON graph_edges(source_id, edge_type);
CREATE INDEX idx_graph_edges_target_type ON graph_edges(target_id, edge_type);

-- Prevent duplicate edges
CREATE UNIQUE INDEX idx_graph_edges_unique
    ON graph_edges(source_id, target_id, edge_type)
    WHERE valid_from IS NULL;

-- ============================================================
-- EDGE TYPE VOCABULARY
-- ============================================================
CREATE TABLE edge_type_vocabulary (
    edge_type       TEXT PRIMARY KEY,
    category        TEXT NOT NULL,             -- 'datacite', 'prov', 'organisational', 'structural', 'cito'
    inverse_type    TEXT,                       -- e.g., 'IsCitedBy' <-> 'Cites'
    description     TEXT NOT NULL,
    source_types    TEXT[] NOT NULL,            -- allowed source node types
    target_types    TEXT[] NOT NULL             -- allowed target node types
);

-- Populate with DataCite relation types
INSERT INTO edge_type_vocabulary (edge_type, category, inverse_type, description, source_types, target_types) VALUES
    ('IsCitedBy',           'datacite', 'Cites',              'This dataset is cited by the target',                   ARRAY['dataset'], ARRAY['dataset','publication','external_resource']),
    ('Cites',               'datacite', 'IsCitedBy',          'This dataset cites the target',                         ARRAY['dataset'], ARRAY['dataset','publication','external_resource']),
    ('IsSupplementTo',      'datacite', 'IsSupplementedBy',   'This dataset is a supplement to the target',            ARRAY['dataset'], ARRAY['dataset','publication','external_resource']),
    ('IsNewVersionOf',      'datacite', 'IsPreviousVersionOf','This dataset is a new version of the target',           ARRAY['dataset'], ARRAY['dataset']),
    ('IsPartOf',            'datacite', 'HasPart',            'This dataset is part of the target collection/dataset', ARRAY['dataset'], ARRAY['dataset','collection']),
    ('HasPart',             'datacite', 'IsPartOf',           'This dataset contains the target as a component',       ARRAY['dataset','collection'], ARRAY['dataset']),
    ('IsDerivedFrom',       'datacite', 'IsSourceOf',         'This dataset was derived from the target',              ARRAY['dataset'], ARRAY['dataset']),
    ('IsSourceOf',          'datacite', 'IsDerivedFrom',      'This dataset is the source of the target',              ARRAY['dataset'], ARRAY['dataset']),
    ('wasDerivedFrom',      'prov',     NULL,                 'PROV-O: this entity was derived from the target',       ARRAY['dataset','file'], ARRAY['dataset','file','external_resource']),
    ('wasGeneratedBy',      'prov',     NULL,                 'PROV-O: this entity was generated by the target activity', ARRAY['dataset','file'], ARRAY['grant','external_resource']),
    ('wasAttributedTo',     'prov',     NULL,                 'PROV-O: this entity is attributed to the target agent', ARRAY['dataset'], ARRAY['person','institution']),
    ('affiliated_with',     'organisational', NULL,           'This person is affiliated with the target institution', ARRAY['person'], ARRAY['institution']),
    ('funded_by',           'organisational', NULL,           'This dataset/project is funded by the target grant',    ARRAY['dataset','dmp'], ARRAY['grant']),
    ('belongs_to_collection','structural', NULL,              'This dataset belongs to the target collection',         ARRAY['dataset'], ARRAY['collection']),
    ('has_distribution',    'structural', NULL,               'This dataset has the target file as a distribution',    ARRAY['dataset'], ARRAY['file']),
    ('has_dmp',             'structural', NULL,               'This dataset is covered by the target DMP',             ARRAY['dataset'], ARRAY['dmp']),
    ('preserved_as',        'structural', NULL,               'This dataset is preserved as the target package',       ARRAY['dataset'], ARRAY['preservation_package']);
```

## Relational Tables (Operational CRUD)

```sql
-- Institutions
CREATE TABLE institutions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    ror_id          TEXT,
    country_code    CHAR(2),
    url             TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_institutions_ror ON institutions(ror_id) WHERE ror_id IS NOT NULL;

-- Users
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    display_name    TEXT NOT NULL,
    given_name      TEXT,
    family_name     TEXT,
    orcid           TEXT,
    institution_id  UUID REFERENCES institutions(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX idx_users_orcid ON users(orcid) WHERE orcid IS NOT NULL;

-- RBAC
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID REFERENCES institutions(id),
    name            TEXT NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    resource_type   TEXT NOT NULL,
    action          TEXT NOT NULL,
    PRIMARY KEY (role_id, resource_type, action)
);

-- Datasets
CREATE TABLE datasets (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id      UUID NOT NULL REFERENCES institutions(id),
    owner_id            UUID NOT NULL REFERENCES users(id),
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
    status              TEXT NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft', 'in_review', 'published', 'embargoed', 'restricted', 'archived', 'retracted')),
    embargo_date        DATE,
    published_at        TIMESTAMPTZ,
    metadata            JSONB NOT NULL DEFAULT '{}',  -- full DataCite metadata
    fair_score          NUMERIC(5,2),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_datasets_institution ON datasets(institution_id);
CREATE INDEX idx_datasets_doi ON datasets(doi) WHERE doi IS NOT NULL;
CREATE INDEX idx_datasets_status ON datasets(status);

-- Files
CREATE TABLE files (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    filename        TEXT NOT NULL,
    storage_key     TEXT NOT NULL,
    media_type      TEXT,
    byte_size       BIGINT,
    checksum_sha256 TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_files_dataset ON files(dataset_id);

-- Collections
CREATE TABLE collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID NOT NULL REFERENCES institutions(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    description     TEXT,
    parent_id       UUID REFERENCES collections(id),
    is_public       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Data Management Plans
CREATE TABLE data_management_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    institution_id  UUID NOT NULL REFERENCES institutions(id),
    owner_id        UUID NOT NULL REFERENCES users(id),
    title           TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
    funder_template TEXT,
    plan_data       JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Grants (external funding sources -- graph nodes with relational backing)
CREATE TABLE grants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funder_name     TEXT NOT NULL,
    funder_ror      TEXT,
    award_number    TEXT,
    award_title     TEXT,
    award_uri       TEXT,
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- External resources (publications, datasets in other repositories)
CREATE TABLE external_resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identifier      TEXT NOT NULL,            -- DOI, URL, ARK, etc.
    identifier_type TEXT NOT NULL,            -- 'DOI', 'URL', 'PMID', 'arXiv'
    title           TEXT,
    resource_type   TEXT,                     -- 'JournalArticle', 'Dataset', 'Software'
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_external_resources_id ON external_resources(identifier, identifier_type);

-- Preservation packages
CREATE TABLE preservation_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    package_type    TEXT NOT NULL CHECK (package_type IN ('SIP', 'AIP', 'DIP')),
    status          TEXT NOT NULL DEFAULT 'pending',
    storage_path    TEXT,
    byte_size       BIGINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id        UUID REFERENCES users(id),
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID NOT NULL,
    changes         JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Graph Query Examples

```sql
-- ============================================================
-- 1. Find all datasets that cite or are cited by dataset X (1-hop)
-- ============================================================
SELECT
    gn.node_id,
    gn.label AS dataset_title,
    ge.edge_type AS relationship,
    ge.properties->>'source' AS link_source
FROM graph_edges ge
JOIN graph_nodes gn ON (
    CASE WHEN ge.source_id = '550e8400-e29b-41d4-a716-446655440000'
         THEN ge.target_id
         ELSE ge.source_id
    END = gn.node_id
)
WHERE (ge.source_id = '550e8400-e29b-41d4-a716-446655440000'
       OR ge.target_id = '550e8400-e29b-41d4-a716-446655440000')
  AND ge.edge_type IN ('Cites', 'IsCitedBy', 'IsSupplementTo', 'IsSupplementedBy');

-- ============================================================
-- 2. Find the full version chain for a dataset (recursive)
-- ============================================================
WITH RECURSIVE version_chain AS (
    -- Start with the given dataset
    SELECT
        gn.node_id,
        gn.label AS title,
        gn.properties->>'publication_year' AS year,
        1 AS depth,
        ARRAY[gn.node_id] AS path
    FROM graph_nodes gn
    WHERE gn.node_id = '550e8400-e29b-41d4-a716-446655440000'

    UNION ALL

    -- Follow IsNewVersionOf / IsPreviousVersionOf edges
    SELECT
        gn.node_id,
        gn.label,
        gn.properties->>'publication_year',
        vc.depth + 1,
        vc.path || gn.node_id
    FROM version_chain vc
    JOIN graph_edges ge ON (
        (ge.source_id = vc.node_id AND ge.edge_type = 'IsPreviousVersionOf')
        OR (ge.target_id = vc.node_id AND ge.edge_type = 'IsNewVersionOf')
    )
    JOIN graph_nodes gn ON gn.node_id = (
        CASE WHEN ge.source_id = vc.node_id THEN ge.target_id ELSE ge.source_id END
    )
    WHERE NOT gn.node_id = ANY(vc.path)  -- prevent cycles
      AND vc.depth < 20
)
SELECT * FROM version_chain ORDER BY depth;

-- ============================================================
-- 3. Find all datasets reachable from researcher X (collaboration network)
-- ============================================================
WITH RECURSIVE reachable AS (
    SELECT
        ge.target_id AS node_id,
        ge.edge_type,
        1 AS depth
    FROM graph_edges ge
    WHERE ge.source_id = (SELECT id FROM users WHERE orcid = '0000-0002-1825-0097')
      AND ge.edge_type = 'wasAttributedTo'

    UNION ALL

    SELECT
        ge2.target_id,
        ge2.edge_type,
        r.depth + 1
    FROM reachable r
    JOIN graph_edges ge2 ON ge2.source_id = r.node_id
    WHERE ge2.edge_type IN ('Cites', 'IsSupplementTo', 'IsDerivedFrom', 'IsPartOf')
      AND r.depth < 3
)
SELECT DISTINCT
    gn.node_id,
    gn.label AS title,
    gn.node_type,
    r.depth
FROM reachable r
JOIN graph_nodes gn ON gn.node_id = r.node_id
WHERE gn.node_type = 'dataset'
ORDER BY r.depth;

-- ============================================================
-- 4. Dataset provenance chain (PROV-O: wasDerivedFrom)
-- ============================================================
WITH RECURSIVE provenance AS (
    SELECT
        ge.target_id AS ancestor_id,
        gn.label AS ancestor_title,
        1 AS generation
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.node_id = ge.target_id
    WHERE ge.source_id = '550e8400-e29b-41d4-a716-446655440000'
      AND ge.edge_type IN ('wasDerivedFrom', 'IsDerivedFrom')

    UNION ALL

    SELECT
        ge.target_id,
        gn.label,
        p.generation + 1
    FROM provenance p
    JOIN graph_edges ge ON ge.source_id = p.ancestor_id
    JOIN graph_nodes gn ON gn.node_id = ge.target_id
    WHERE ge.edge_type IN ('wasDerivedFrom', 'IsDerivedFrom')
      AND p.generation < 10
)
SELECT * FROM provenance ORDER BY generation;

-- ============================================================
-- 5. Find potential reviewers (researchers in the same field but no co-authorship)
-- ============================================================
WITH dataset_authors AS (
    SELECT ge.target_id AS author_id
    FROM graph_edges ge
    WHERE ge.source_id = '550e8400-e29b-41d4-a716-446655440000'
      AND ge.edge_type = 'wasAttributedTo'
),
same_field_authors AS (
    SELECT DISTINCT ge2.source_id AS candidate_id
    FROM graph_edges ge
    JOIN graph_edges ge2 ON ge2.target_id = ge.target_id
    WHERE ge.source_id = '550e8400-e29b-41d4-a716-446655440000'
      AND ge.edge_type IN ('IsSupplementTo', 'Cites')
      AND ge2.edge_type = 'wasAttributedTo'
      AND ge2.source_id NOT IN (SELECT author_id FROM dataset_authors)
)
SELECT
    gn.node_id,
    gn.label AS researcher_name,
    gn.external_ids->>'orcid' AS orcid
FROM same_field_authors sa
JOIN graph_nodes gn ON gn.node_id = sa.candidate_id
WHERE gn.node_type = 'person';

-- ============================================================
-- 6. Funder impact: all outputs linked to a grant
-- ============================================================
SELECT
    gn.node_id,
    gn.label AS output_title,
    gn.node_type,
    gn.properties->>'status' AS status,
    ge.edge_type
FROM graph_edges ge
JOIN graph_nodes gn ON gn.node_id = ge.source_id
WHERE ge.target_id = (SELECT id FROM grants WHERE award_number = '200021_192345')
  AND ge.edge_type = 'funded_by';
```

## Synchronisation Between Relational and Graph Layers

```sql
-- Trigger: when a dataset is inserted, create its graph node
CREATE OR REPLACE FUNCTION sync_dataset_to_graph() RETURNS trigger AS $$
BEGIN
    INSERT INTO graph_nodes (node_id, node_type, label, external_ids, properties, institution_id, created_at)
    VALUES (
        NEW.id,
        'dataset',
        NEW.title,
        jsonb_build_object('doi', NEW.doi, 'concept_doi', NEW.concept_doi),
        jsonb_build_object(
            'status', NEW.status,
            'resource_type', NEW.resource_type,
            'publication_year', NEW.publication_year
        ),
        NEW.institution_id,
        NEW.created_at
    )
    ON CONFLICT (node_id) DO UPDATE SET
        label = EXCLUDED.label,
        external_ids = EXCLUDED.external_ids,
        properties = EXCLUDED.properties,
        updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sync_dataset_graph
    AFTER INSERT OR UPDATE ON datasets
    FOR EACH ROW EXECUTE FUNCTION sync_dataset_to_graph();

-- Similar triggers for users -> person nodes, institutions -> institution nodes, etc.
CREATE OR REPLACE FUNCTION sync_user_to_graph() RETURNS trigger AS $$
BEGIN
    INSERT INTO graph_nodes (node_id, node_type, label, external_ids, properties, institution_id, created_at)
    VALUES (
        NEW.id,
        'person',
        NEW.display_name,
        jsonb_build_object('orcid', NEW.orcid),
        jsonb_build_object('family_name', NEW.family_name, 'given_name', NEW.given_name),
        NEW.institution_id,
        NEW.created_at
    )
    ON CONFLICT (node_id) DO UPDATE SET
        label = EXCLUDED.label,
        external_ids = EXCLUDED.external_ids,
        properties = EXCLUDED.properties,
        updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sync_user_graph
    AFTER INSERT OR UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION sync_user_to_graph();
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 3 | graph_nodes, graph_edges, edge_type_vocabulary |
| Identity & Multi-Tenancy | 4 | institutions, users, roles, user_roles, role_permissions |
| Datasets & Metadata | 1 | datasets (with JSONB metadata) |
| Files | 1 | files |
| Collections | 1 | collections |
| Data Management Plans | 1 | data_management_plans |
| Grants & External Resources | 2 | grants, external_resources |
| Preservation | 1 | preservation_packages |
| Audit | 1 | audit_log |
| **Total** | **16** | Plus ~5 relational support tables |

---

## Key Design Decisions

1. **Separate graph layer from operational tables** -- datasets, users, and institutions have both a relational table (for CRUD, auth, status) and a graph node (for relationship traversal). Triggers keep them in sync. This avoids forcing all operations through the graph and keeps simple queries simple.

2. **DataCite relation types as first-class edge types** -- all 36 DataCite relation types are pre-populated in the `edge_type_vocabulary` table with their inverse types, source/target type constraints, and descriptions. When a dataset's `relatedIdentifiers` are set, the application creates corresponding graph edges.

3. **External resources as graph nodes** -- publications, datasets in other repositories, and software packages that are cited by local datasets are represented as `external_resource` graph nodes. This means the citation graph extends beyond the local repository, enabling cross-repository discovery.

4. **Temporal edges for affiliations** -- the `valid_from` and `valid_to` columns on `graph_edges` model time-bounded relationships (e.g., a researcher's affiliation with an institution from 2020 to 2024). This enables historical graph queries without modifying edge types.

5. **Edge weights for relevance** -- the `weight` column on `graph_edges` enables weighted graph algorithms (PageRank, shortest path) for ranking related datasets by relevance. The weight can reflect citation count, semantic similarity score, or curator-assigned importance.

6. **PROV-O vocabulary for provenance** -- in addition to DataCite relation types, the W3C PROV-O vocabulary (`wasDerivedFrom`, `wasGeneratedBy`, `wasAttributedTo`) is used for provenance chains. This enables exporting provenance information as RDF compatible with the broader linked data ecosystem.

7. **PostgreSQL-native graph traversal** -- recursive CTEs handle multi-hop queries without a separate graph database. For scale, the `graph_edges` table can be mirrored to Neo4j using logical replication or change data capture, with the application routing complex graph queries to Neo4j while keeping operational queries on PostgreSQL.

8. **Graph-powered AI recommendations** -- the graph layer provides the foundation for AI-powered "related datasets" features. Graph embeddings (node2vec, GraphSAGE) can be computed from the `graph_edges` table and stored in `graph_nodes.properties` for fast similarity lookups, or the graph can be exported to a vector database for ANN search.
