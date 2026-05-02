# Research Data Management — Feature & Functionality Survey

> Candidate #276 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | URL |
|------|------|-----|
| Dataverse (Harvard) | Open-source / Hosted | https://dataverse.org/ |
| Zenodo (CERN) | Free SaaS | https://zenodo.org/ |
| Open Science Framework (OSF) | Free SaaS | https://osf.io/ |
| DMPTool | Free SaaS | https://dmptool.org/ |
| DMP Online | Free SaaS | https://dmponline.dcc.ac.uk/ |
| Figshare | SaaS | https://figshare.com/ |
| CKAN | Open-source | https://ckan.org/ |
| Invenio RDM | Open-source | https://inveniordm.docs.cern.io/ |
| F-UJI | Free assessment tool | https://www.f-uji.net/ |
| Arkivum | Commercial SaaS | https://www.arkivum.com/ |

## Core Features by Solution (Summary)

**Dataverse**: FAIR-compliant institutional repository with DOI minting, rich metadata, version control, and persistent identifiers. Strong academic credibility.

**Zenodo**: Free EU-backed repository for all research outputs with automatic DOI generation, zero cost, and excellent EU mandate compliance. Limited sensitive data access controls.

**OSF**: Comprehensive research lifecycle platform covering project management, collaboration, data storage, version control, and public sharing. Broad workflow coverage.

**DMPTool**: Data Management Plan creation focused on funder requirements and templates. DMP-only, not active data management.

**DMP Online**: UK/European equivalent to DMPTool with ORCID and OpenAIRE integration. European funder focused.

**Figshare**: Research output repository with publisher integrations and metrics. Lighter on metadata than specialized platforms.

**CKAN**: Extensible open-source data management and cataloging system. Requires technical configuration.

**Invenio RDM**: Community-driven open-source platform underlying Zenodo with institutional deployment capability. High setup investment.

**F-UJI**: Automated FAIR assessment scoring against FAIRsFAIR criteria. Assessment tool only, not management platform.

**Arkivum**: Commercial long-term digital preservation service with institutional support and compliance guarantees.

## Cross-Cutting Features

**Must-have**: Dataset versioning, persistent identifier (DOI) assignment, FAIR metadata support, repository storage, search and discovery, access control, audit trail, integration with ORCID/researcher identifiers.

**Differentiating**: FAIR assessment automation, data management plan templates and workflows, institutional deployment options, long-term preservation guarantees, schema.org markup for SEO, funder-specific integrations, sensitive data governance.

**Underserved**: Automated FAIR compliance checking across dataset lifecycle, machine-actionable data management plans, linked open data integration, automated metadata harvesting from lab systems, version control integrated with analysis workflows, cost accounting for data storage.

**AI-augmentation**: Automated metadata generation from dataset content, automated FAIR improvement recommendations, cross-repository duplicate detection, semantic search across heterogeneous datasets, dataset quality scoring from statistical analysis.

## Legal & IP Summary

Open-source platforms (Dataverse, CKAN, Invenio RDM) are freely available; FAIR principles and Dublin Core metadata standards are public. Zenodo and OSF are non-profit services. No patent encumbrances identified.

## Recommended Feature Scope

**Must-have (MVP)**
- Dataset versioning with change tracking
- Persistent identifier (DOI) minting and assignment
- FAIR metadata support (Dublin Core minimum)
- Cloud storage backend for data preservation
- Full-text and faceted search and discovery
- Role-based access control for sensitive data
- User authentication via institutional or social credentials
- Audit trail for compliance and reproducibility
- ORCID integration for researcher attribution

**Should-have (v1.1)**
- Automated FAIR assessment scoring with improvement recommendations
- Data Management Plan (DMP) templates and creation workflows
- Institutional deployment options (self-hosted or SaaS)
- Long-term preservation and archival guarantees
- Schema.org markup for search engine discoverability
- Funder template integration (NSF, NIH, European Commission)
- Sensitive data governance and secure access workflows
- Automated metadata generation from data files
- REST API for integration with analysis workflows

**Nice-to-have (backlog)**
- Machine-actionable data management plans (DMP Common Standard)
- Linked open data (RDF) export and integration
- Automated metadata harvesting from laboratory information systems
- Version control integration with Jupyter notebooks and code
- Statistical quality assessment and profiling
- Cross-repository duplicate detection
- Semantic search across heterogeneous datasets
- Data usage metrics and citation tracking
- Machine learning-based data classification
