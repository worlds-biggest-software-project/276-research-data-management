# Research Data Management

> Candidate #276 · Researched: 2026-05-02

## Existing Products and Software Packages

| Tool | Description | Type | Pricing | Strengths / Weaknesses |
|------|-------------|------|---------|------------------------|
| Dataverse (Harvard) | Open-source institutional repository for sharing, preserving, and citing research data with DOI assignment and rich metadata | Open source / Hosted | Free (self-hosted); hosted instances institutional | Strong FAIR compliance and DOI integration; requires IT infrastructure to self-host |
| Zenodo (CERN) | Free open repository for research datasets, software, and publications with DOI minting and versioning | Free SaaS | Free | Completely free; excellent EU mandate compliance; limited access control for sensitive data |
| Open Science Framework (OSF) | Free open-source platform for the full research lifecycle including data storage, version control, collaboration, and sharing | Free SaaS | Free | Broad research workflow coverage; limited advanced metadata and access governance |
| DMPTool | US-focused platform for creating, managing, and submitting data management plans required by funders | Free SaaS | Free | Funder template library; limited to DMP creation, not active data management |
| DMP Online | UK/European DMP creation and management tool integrated with ORCID and OpenAIRE | Free SaaS | Free | Wide European funder support; DMP-only scope |
| Figshare | Research data and output repository with institutional and publisher licensing | SaaS | Free personal; institutional custom | Publisher integrations; less metadata depth than Dataverse |
| CKAN | Open-source data management system widely used by governments and research institutions | Open source | Free (self-hosted) | Highly extensible; requires technical configuration |
| Invenio RDM | Community-driven open-source RDM platform underlying Zenodo, built for institutional deployment | Open source | Free (self-hosted) | Highly configurable; significant setup and maintenance investment |
| F-UJI | Web service for programmatic FAIR data assessment against FAIRsFAIR metrics | Free tool | Free | Objective FAIR scoring; assessment-only, not a management tool |
| Arkivum | Commercial long-term digital preservation and research data management for institutions | SaaS | Custom (institutional) | Strong preservation guarantees; premium pricing |

## Relevant Industry Standards or Protocols

- **FAIR Principles (Findable, Accessible, Interoperable, Reusable)** — foundational framework for research data management, now mandated by NSF, NIH, European Commission, and major journals
- **Dublin Core Metadata Standard** — baseline metadata vocabulary for describing research data objects
- **DataCite Metadata Schema** — standard for persistent identifier (DOI) metadata for research datasets
- **ORCID** — persistent researcher identifier integrated across RDM platforms for attribution and disambiguation
- **Schema.org Dataset** — structured data markup enabling dataset discovery by search engines and aggregators
- **OpenAIRE Guidelines** — European open access and data sharing guidelines aligned with Horizon funding requirements
- **DMP Common Standard (RDMO)** — machine-actionable data management plan format enabling funder system integration
- **BagIt (RFC 8493)** — file packaging format for reliable data transfer and long-term preservation

## Available Research Materials

1. Wilkinson, M.D. et al. (2016). *The FAIR Guiding Principles for scientific data management and stewardship*. Scientific Data. https://www.nature.com/articles/sdata201618
2. OpenAIRE (2024). *How to make your data FAIR*. https://www.openaire.eu/how-to-make-your-data-fair
3. Cornell Data Services (2025). *Preparing FAIR data for reuse and reproducibility*. https://data.research.cornell.edu/data-management/sharing/fair/
4. Harvard Medical School Data Management (2025). *Electronic Lab Notebooks and Data Management*. https://datamanagement.hms.harvard.edu/collect-analyze/electronic-lab-notebooks
5. DevOpsSchool (2026). *Top 10 Research Data Management Platforms: Features, Pros, Cons & Comparison*. https://www.devopsschool.com/blog/top-10-research-data-management-platforms-features-pros-cons-comparison/
6. KU Leuven / Zenodo (2025). *Development of an Integrated Lifecycle of RDM Tools: Looking Back and Forward*. https://zenodo.org/records/15008767
7. IDCC26 (2026). *FAIR Research Data Management training materials presented at the 20th International Digital Curation Conference*. https://zenodo.org
8. Zenodo (2026). *From RDM Software to Semantic Portals: Leveraging Dataverse as a Flexible Framework*. https://zenodo.org/records/16736232

## Market Research

**Market Size:** The global research data management market is an emerging segment within the broader research informatics and library technology space. Institutional spending on RDM infrastructure is estimated in the hundreds of millions annually across universities, research institutes, and government labs; exact market sizing varies widely across analysts. The adjacent open science infrastructure market is estimated to be growing at 10–15% CAGR as funder mandates drive adoption.

**Funding:** Most foundational tools (Zenodo, OSF, Dataverse, DMPTool) are funded by CERN, the Laura and John Arnold Foundation, and government research agencies (NIH, NSF, EU Horizon). Commercial players (Arkivum, Figshare) operate on institutional subscription models. The 2025 NIH Data Management and Sharing Policy and EU Horizon Europe requirements are the primary demand drivers.

**Pricing Landscape:** A large proportion of RDM tools are free or open source (Zenodo, OSF, DMPTool, eLabFTW), subsidised by research funders. Institutional deployments of Dataverse, Invenio RDM, and CKAN require IT investment but no software licensing fees. Commercial tools like Arkivum and enterprise Figshare are custom-priced for institutions, typically $20,000–$200,000/yr depending on storage and user scale.

**Key Buyer Personas:** Research data managers and librarians at universities and research institutes; principal investigators required to comply with funder DMP policies; research IT teams deploying institutional repositories; grant administrators ensuring data sharing plan compliance; publishers requiring data availability statement compliance.

**Notable Trends:** The 2025 NIH and EU Horizon mandatory data management and sharing policies have significantly accelerated RDM platform adoption. Machine-actionable DMPs (maDMPs) are replacing static documents. FAIR assessment tooling (F-UJI, FAIR Evaluator) is being embedded into institutional workflows. Federated repository networks are emerging to enable cross-institution dataset discovery without centralised storage.

## AI-Native Opportunity

- Automated metadata generation that analyses uploaded datasets and suggests discipline-appropriate metadata fields, controlled vocabulary terms, and structured descriptions, dramatically reducing the burden of manual cataloguing
- Intelligent DMP drafting assistant that generates funder-compliant data management plans from project descriptions, automatically populating repository selections, sharing timelines, and budget estimates
- FAIR compliance scoring with actionable remediation guidance that evaluates deposited datasets against FAIRsFAIR metrics and suggests specific improvements (adding persistent identifiers, linking to related publications, clarifying licences)
- Cross-repository dataset linkage discovery using semantic similarity to identify related datasets across Zenodo, Dataverse, Figshare, and discipline-specific repositories that should be interlinked for reuse
- Research data lifecycle monitoring that tracks dataset access, citation, and reuse events and proactively alerts researchers when their data needs updating, archiving, or when a preservation action is due
