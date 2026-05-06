# Standards & API Reference

> Project: Research Data Management · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 11179:2023 — Metadata Registries**
- URL: https://www.iso.org/standard/78916.html
- Provides guidance on structuring metadata elements and registries so that definitions and data values remain consistent across systems. Directly relevant for establishing controlled vocabularies and metadata element registries in a RDM platform.

**ISO 19115 — Geographic Information Metadata**
- URL: https://www.iso.org/standard/53798.html
- Standard for geographic data metadata, enabling consistent data exchange across catalogues. Relevant for geospatial research datasets that require location-aware metadata fields and spatial coverage descriptions.

**ISO 8601 — Date and Time Representation**
- URL: https://www.iso.org/iso-8601-date-and-time-format.html
- Standardises how dates and times are written, essential for consistent timestamps in dataset versioning, embargo dates, access expiry, and audit trail events.

**ISO 8000-210:2024 — Data Quality**
- URL: https://www.iso.org/standard/81745.html
- Adds data quality principles covering accuracy, completeness, and validation of metadata. Applicable to automated FAIR assessment scoring and metadata quality feedback features.

**ISO 14721 — Open Archival Information System (OAIS)**
- URL: https://www.iso.org/standard/57284.html
- The reference model for long-term digital preservation, defining submission, archival storage, and dissemination information packages. Foundational for any platform offering long-term data preservation guarantees; underpins BagIt and OCFL implementations.

### W3C & IETF Standards

**W3C DCAT (Data Catalog Vocabulary) — Version 2**
- URL: https://www.w3.org/TR/vocab-dcat-2/
- An RDF vocabulary designed to facilitate interoperability between data catalogues published on the web. DCAT is the W3C standard most tightly aligned with FAIR implementation; DCAT-AP is the European Commission application profile fostered for cross-portal interoperability. DCAT 2 provides equivalents to all mandatory DataCite metadata elements.

**W3C Schema.org Dataset**
- URL: https://schema.org/Dataset
- Structured data vocabulary for describing datasets in web pages. Adopted by Google Dataset Search and used by all major repositories for SEO-driven dataset discovery. An AI-native RDM platform should emit Schema.org JSON-LD markup for all published datasets.

**RFC 8493 — BagIt File Packaging Format**
- URL: https://www.rfc-editor.org/rfc/rfc8493.html
- Defines a hierarchical file layout convention for packaging arbitrary digital content for reliable transport via physical media and network transfer. Widely adopted by the Library of Congress, Dryad, NSF DataONE, and Rockefeller Archive Center for dataset export and ingest.

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Defines HTTP method semantics (GET, POST, PUT, DELETE) underlying all REST APIs in the RDM ecosystem. Directly relevant to API design and compliance for the platform's own REST API.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The authorisation framework used by ORCID, Zenodo, OSF, Figshare, and Invenio RDM for researcher authentication and delegated access. Required for institutional SSO integrations and third-party API access.

### Data Model & API Specifications

**DataCite Metadata Schema 4.x**
- URL: https://schema.datacite.org/
- The standard list of core metadata properties for accurate and consistent identification of a research dataset for citation and retrieval. Managed by the DataCite consortium; as of January 2025 Schema 3 is no longer supported and Schema 4 is mandatory for DOI registration. Provides the canonical data model for dataset metadata fields.

**Dublin Core Metadata Standard**
- URL: https://www.dublincore.org/specifications/dublin-core/
- A domain-agnostic basic metadata vocabulary of 15 elements. The minimum metadata standard for OAI-PMH interoperability and widely used as the baseline layer in Dataverse, CKAN, and Invenio RDM.

**OAI-PMH (Open Archives Initiative Protocol for Metadata Harvesting) v2.0**
- URL: https://www.openarchives.org/pmh/
- A low-barrier mechanism for repository interoperability based on HTTP and XML. The most common API in the cultural heritage and research sector for aggregating metadata across repositories. Implementations must at minimum support Dublin Core; used by Dataverse, Zenodo, DSpace, Invenio RDM, and Fedora.

**DDI (Data Documentation Initiative) — Codebook and Lifecycle**
- URL: https://ddialliance.org/
- An international XML-based standard for describing surveys, questionnaires, and social, behavioural, and economic science datasets. DDI Lifecycle (version 3) documents datasets at each stage from conceptualisation through reuse. DDI version 4 also supports RDF and JSON. Essential for platforms serving social science research communities.

**PREMIS (Preservation Metadata: Implementation Strategies) v3.0**
- URL: https://www.loc.gov/standards/premis/
- The international Library of Congress standard for metadata supporting the preservation of digital objects. Built on five entities: Intellectual Entities, Objects, Events, Rights, and Agents. Implemented in commercial and open-source preservation tools worldwide; necessary for any platform offering long-term preservation SLAs.

**OCFL (Oxford Common File Layout) v1.1**
- URL: https://ocfl.io/1.1.0/spec/
- An application-independent specification for storing digital information in a structured, transparent, and predictable manner. Designed for long-term preservation with requirements for completeness, parsability, robustness, and support for cloud object stores. Supports versioning (unlike BagIt) and can store BagIt objects internally.

**RDA DMP Common Standard for Machine-Actionable DMPs (maDMPs)**
- URL: https://www.rd-alliance.org/group/dmp-common-standards-wg/outcomes/rda-dmp-common-standard-machine-actionable-data-management
- A Research Data Alliance metadata application profile (version 1.1, 2020) enabling automatic exchange, integration, and validation of data management plan information between systems. Required for compliance with funder expectations of machine-actionable DMPs and integration with DMPTool and DMP Online.

**CERIF (Common European Research Information Format) & CERIF API v1.0**
- URL: https://eurocris.org/cerif/cerif-api
- An EU recommendation standard data model for research information enabling interoperability between Current Research Information Systems (CRIS). The CERIF API specification defines a standard interface for third-party access to research information. Relevant for institutional integrations where the RDM platform must connect to a CRIS or PURE system.

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) — Delegated Authorisation**
- URL: https://oauth.net/2/
- The industry-standard authorisation framework used across all major RDM platforms for institutional SSO, ORCID login, and API access delegation. Required for any researcher-facing integration.

**OpenID Connect 1.0**
- URL: https://openid.net/connect/
- An identity layer on top of OAuth 2.0 providing authenticated researcher identity and institutional SSO via common providers (ORCID, Google, institutional IdPs). Used by Dataverse, Invenio RDM, and OSF.

**ORCID OAuth 2.0 — Researcher Identity**
- URL: https://info.orcid.org/documentation/integration-and-api-faq/
- ORCID integrations use three-legged OAuth 2.0 to authenticate researchers and request permission to read or write ORCID records. Scopes include `/authenticate`, `/read-limited`, `/activities/update`. Required for attribution in any compliant RDM platform.

**GDPR / EU General Data Protection Regulation (2016/679)**
- URL: https://gdpr-info.eu/
- The EU data protection framework with specific research provisions that permit processing of sensitive personal data for scientific research purposes under appropriate safeguards. Any RDM platform handling personal or sensitive research data must address GDPR compliance, including data minimisation, access controls, and DPIAs for high-risk processing.

**UK Data Protection Act 2018**
- URL: https://www.legislation.gov.uk/ukpga/2018/12/contents
- The UK supplement to GDPR defining research-specific exemptions and Data Protection Impact Assessment (DPIA) requirements. Relevant for UK-based institutional deployments.

**NIH Data Management and Sharing Policy (Effective 2023)**
- URL: https://grants.nih.gov/policy-and-compliance/policy-topics/sharing-policies/dms/policy-overview
- US federal mandate (effective January 25, 2023) requiring all NIH-funded researchers to submit a Data Management and Sharing Plan describing how scientific data will be managed and shared. Compliance is a term and condition of NIH awards. Major demand driver for RDM adoption in US research institutions.

### MCP Server Specifications

The Model Context Protocol (MCP) is applicable to an AI-native RDM platform in the following contexts:
- An MCP server could expose dataset search, metadata retrieval, DOI minting, and FAIR assessment tools to AI assistants and LLM-powered research workflows.
- MCP tools relevant to this project include: `search_datasets`, `get_dataset_metadata`, `mint_doi`, `score_fair_compliance`, `generate_dmp_draft`.
- Reference: https://modelcontextprotocol.io/specification

---

## Similar Products — Developer Documentation & APIs

### Dataverse (Harvard)

- **Description:** Open-source institutional research data repository with DOI minting, rich metadata, version control, and persistent identifiers. Backed by Harvard and widely deployed by universities worldwide.
- **API Documentation:** https://guides.dataverse.org/en/latest/api/native-api.html
- **SDKs/Libraries:** Python client (pyDataverse): https://pydataverse.readthedocs.io/; R client (dataverse): https://cran.r-project.org/package=dataverse
- **Developer Guide:** https://guides.dataverse.org/en/latest/developers/
- **Standards:** REST/JSON, OAI-PMH, OpenAPI (via /openapi endpoint on Payara deployments), DataCite metadata schema, Dublin Core
- **Authentication:** API token via `X-Dataverse-key` header or `key` query parameter; OAuth 2.0 for researcher authentication

### Zenodo (CERN)

- **Description:** Free, EU-backed general-purpose repository for all research outputs (datasets, software, publications) with automatic DOI generation and zero cost. Built on Invenio RDM.
- **API Documentation:** https://developers.zenodo.org/
- **SDKs/Libraries:** No official SDK; community Python wrappers available; zenodopy library (community)
- **Developer Guide:** https://developers.zenodo.org/#quickstart-upload
- **Standards:** REST/JSON, OAI-PMH, DataCite metadata schema, Schema.org Dataset markup
- **Authentication:** Personal access tokens; OAuth 2.0

### InvenioRDM (CERN / Community)

- **Description:** The open-source institutional RDM platform underlying Zenodo, built for institutional deployment with extensive configurability and a community of adopters across major research institutions.
- **API Documentation:** https://inveniordm.docs.cern.ch/reference/rest_api_index/
- **SDKs/Libraries:** Example repository: https://github.com/inveniosoftware/docs-invenio-rdm-restapi-example
- **Developer Guide:** https://inveniordm.docs.cern.ch/
- **Standards:** REST/JSON, OAI-PMH, DataCite Metadata Schema, Dublin Core, DCAT, Schema.org
- **Authentication:** Bearer tokens (generated via user account settings); OAuth 2.0 for institutional SSO

### Open Science Framework (OSF)

- **Description:** Free open-source platform by the Center for Open Science covering the full research lifecycle including project management, data storage, version control, and public sharing.
- **API Documentation:** https://developer.osf.io/
- **SDKs/Libraries:** No official SDK; community Python wrapper (osfclient) available
- **Developer Guide:** https://developer.osf.io/ (generated from OpenAPI/swagger spec)
- **Standards:** REST/JSON, JSON:API, OpenAPI 3.x specification (swagger.yaml)
- **Authentication:** OAuth 2.0 (recommended for third-party apps); personal access tokens

### Figshare

- **Description:** Research output repository with publisher integrations, metrics, and institutional/personal licensing. Accepts datasets, code, figures, and other research outputs.
- **API Documentation:** https://docs.figshare.com/
- **SDKs/Libraries:** No official SDK; API documented with swagger.json for code generation
- **Developer Guide:** https://info.figshare.com/user-guide/how-to-use-the-figshare-api/
- **Standards:** REST/JSON (served exclusively over HTTPS); no rate limiting but 1 req/s recommended; OAuth 2.0
- **Authentication:** OAuth 2.0; personal access tokens

### CKAN

- **Description:** Open-source data management and cataloguing system widely deployed by governments and research institutions; highly extensible via plugins.
- **API Documentation:** https://docs.ckan.org/en/latest/api/
- **SDKs/Libraries:** ckanapi Python library: https://github.com/ckan/ckanapi; R package: ckanr
- **Developer Guide:** https://docs.ckan.org/en/latest/maintaining/
- **Standards:** RPC-style REST/JSON (Action API); DCAT; OAI-PMH via extension; returns 200 OK for all responses with error detail in JSON body
- **Authentication:** API token (Bearer or `Authorization` header); configurable plugin-based auth

### DataCite

- **Description:** International DOI registration agency for research datasets and scholarly outputs. Provides the canonical DOI minting and metadata registration infrastructure used by Dataverse, Zenodo, Figshare, and Invenio RDM.
- **API Documentation:** https://support.datacite.org/docs/api
- **SDKs/Libraries:** Python: datacite library (https://github.com/inveniosoftware/datacite); Ruby gem available
- **Developer Guide:** https://support.datacite.org/docs/api-create-dois; Postman collection available
- **Standards:** REST/JSON following JSON:API specification; DataCite Metadata Schema 4.x (Schema 3 deprecated January 2025)
- **Authentication:** Member API requires HTTP Basic Auth credentials; Public API is unauthenticated

### ORCID

- **Description:** Persistent researcher identifier registry integrating with all major RDM platforms for attribution and disambiguation of researcher identity.
- **API Documentation:** https://info.orcid.org/documentation/integration-and-api-faq/
- **SDKs/Libraries:** Python: python-orcid (community); Java SDK available for member organisations
- **Developer Guide:** https://orcid.github.io/orcid-api-tutorial/
- **Standards:** REST/JSON and XML; OAuth 2.0 three-legged authorisation
- **Authentication:** OAuth 2.0; scopes include `/authenticate`, `/read-limited`, `/activities/update`, `/webhook`

### F-UJI (FAIR Assessment Service)

- **Description:** Web service for programmatic FAIR data assessment against FAIRsFAIR metrics. Scores datasets against the 17 FAIR sub-principles and returns structured assessment results.
- **API Documentation:** https://www.f-uji.net/index.php?action=home (REST API available)
- **SDKs/Libraries:** No official SDK; REST/JSON API accessible programmatically
- **Developer Guide:** https://github.com/pangaea-data-publisher/fuji
- **Standards:** REST/JSON; FAIRsFAIR Data Object Assessment Metrics
- **Authentication:** HTTP Basic Auth for the API endpoint

---

## Notes

**Evolving areas:**
- Machine-actionable DMPs (maDMPs) are still maturing; the RDA DMP Common Standard v1.1 is the current reference but uptake in funder systems is uneven.
- The CERIF API v1.0 is a relatively new specification; adoption is primarily in European CRIS systems.
- MCP (Model Context Protocol) has no established conventions for RDM yet; an AI-native platform has an opportunity to define the standard MCP server interface for dataset discovery and management.
- OCFL v1.1 is the current stable specification; cloud-native object store adapters are still being standardised in the community.

**Gap:** No single unified OpenAPI specification covers the cross-repository dataset search use case. ResourceSync (NISO Z39.99) is an emerging alternative to OAI-PMH for more efficient change notification between repositories but adoption in the RDM space remains limited.
