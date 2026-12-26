# Awesome-Fine-Grained-Data-Access-Control

## Top Fine-Grained Data Access Control Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Fine-Grained Authorization (FGA / ReBAC / ABAC / RBAC), Google Zanzibar-Inspired Relationship Engines, Policy-as-Code (Rego/Cedar), Dynamic Data Masking & Row/Column-Level Database Security, and Just-in-Time (JIT) Privileged Access*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Fine-Grained Data Access Control**. These authorization engines, policy decision points (PDPs), data security governance planes, and database proxies enforce attribute-based (ABAC), relationship-based (ReBAC), and role-based (RBAC) policies at runtime—controlling exactly which user, microservice, or AI agent can read or mutate specific rows, columns, files, or API fields.



**Examples** include Palantir Foundry Information Access Controls (Markings & Mandatory Controls), Immuta, Privacera, Permit.io, Cerbos Cloud, AuthZed (SpiceDB Cloud), Oso Cloud, Cyral, Veza, and Opal Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship Google Zanzibar relationship-based authorization servers (OpenFGA, SpiceDB, Ory Keto, Permify, Warrant), policy-as-code engines (Open Policy Agent, Cerbos, Cedar, Casbin), big-data & lakehouse row/column access governance (Apache Ranger, Lakekeeper/Apache Polaris), and database Row-Level Security & masking proxies (PostgreSQL RLS + pg_tle, ProxySQL, Teleport) — ideal for security architects, platform engineers, data governance leads, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry Information Access Controls (Markings & CBAC)](https://palantir.com)** | Mandatory classification-based and purpose-based access control system propagating security markings, project boundaries, and row/column policies automatically across datasets, Ontology objects, and AIP agents. | ~$10,000–$50,000+/month (enterprise contracts) | No permanent free tier; structured Pilots / AIP Bootcamps available by arrangement | Public (NYSE: PLTR); multi-billion-dollar annual revenue & tens/hundreds of billions market cap |
| **[Veza](https://veza.com)** | Identity Security and Authorization Graph platform mapping effective permissions from identity providers down to individual cloud buckets, Snowflake tables, and SaaS records. | Enterprise subscription (custom quote per identity & data source) | No permanent free tier; guided PoC / custom demo via enterprise sales | ~$1B–$1.2B acquisition valuation by ServiceNow (Dec 2025); $808M Series D valuation |
| **[Immuta](https://immuta.com)** | Automated Data Security Platform enforcing dynamic attribute-based access control (ABAC), row-level filtering, column masking, and differential privacy across Snowflake, Databricks, BigQuery, and Redshift. | Tens of thousands/year (enterprise quote by user & connector count) | No permanent free tier; guided PoC / free trial available upon request | $1B valuation (Series E); ~$110M–$114M est. annual revenue |
| **[Privacera](https://privacera.com)** | Cloud data security and governance platform (built by the creators of Apache Ranger) providing centralized row/column-level permissions, PII discovery, and encryption across multi-cloud lakes and AI pipelines. | ~$100,000/year (AWS Marketplace Starter Pack) | No permanent free tier; enterprise PoC / free trial upon request | ~$22M–$38.5M est. ARR ($63M–$67M+ total funding) |
| **[Opal Security](https://opal.dev)** | Identity governance and Just-in-Time (JIT) access platform automating least-privilege approval workflows, time-bound role elevations, and access reviews across databases and cloud infrastructure. | ~$120/user/year (AWS Marketplace) or $30,000/year (Opal Zero) | No permanent free tier; demo-based evaluation via sales | ~$10M–$17M+ est. annual revenue ($59M total funding) |
| **[Cyral](https://cyral.com)** | Cloud-native data security proxy intercepting database and warehouse traffic to enforce SSO/MFA, row/column masking, query-level access policies, and real-time data activity monitoring. | ~$50/month (basic access control) to $525/month (Pro) | Free forever plan with basic database discovery and single-user limit | $25M acquisition by Varonis (Mar 2025); ~$5M–$10M est. pre-acquisition ARR |
| **[Permit.io](https://permit.io)** | Full-stack Authorization-as-a-Service platform uniting RBAC, ABAC, and ReBAC policy modeling with a no-code UI, GitOps policy-as-code sync (OPA/Cedar), and low-latency edge PDPs. | $150/month (Startup tier, up to 10K–25K MAUs) | Free forever Community tier: 1,000 MAUs, 20 tenants, 3 environments, unlimited queries, 14-day logs | ~$40M est. valuation; ~$1.5M+ est. ARR ($14M+ total funding) |
| **[AuthZed (SpiceDB Dedicated & Serverless)](https://authzed.com)** | Enterprise-managed Google Zanzibar relationship-based access control (ReBAC) service powered by SpiceDB for ultra-low-latency, globally consistent fine-grained permissions. | $2/hour (AuthZed Cloud pay-as-you-go) | No managed cloud free tier; self-hosted SpiceDB is free forever (Apache 2.0, unlimited) | ~$10M–$50M+ est. valuation; ~$3.4M–$4M est. ARR ($16M total funding) |
| **[Cerbos Cloud](https://cerbos.dev)** | Managed control plane for the open-source Cerbos authorization engine offering collaborative YAML policy authoring, CI/CD testing, audit logs, and globally distributed policy decision points. | $25/month (Development plan, 100 MAPs) | Free forever PoC tier: 100 MAPs, 1 workspace, 2 developers, 2 simultaneous PDPs, 1-week logs (3-month trial expands limits) | ~$11M–$15.3M total funding (private valuation undisclosed) |
| **[Oso Cloud](https://osohq.com)** | Developer-first authorization service combining a declarative Polar policy language with distributed relationship storage to enforce RBAC, ReBAC, and ABAC checks in milliseconds. | $149/month (Startup / Pro tier) | Free forever Developer tier: 4 concurrent requests, rate-limited reads/writes, 20s query timeout | Acquired by Tiny Ltd. (private valuation/revenue undisclosed) |



## Open-Source GitHub Projects



- **[OpenFGA (`openfga/openfga`)](https://github.com)**  

  Flagship CNCF open-source Google Zanzibar-inspired Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta—providing expressive DSL modeling, SDKs, and sub-10ms authorization checks.



- **[SpiceDB (`authzed/spicedb`)](https://github.com)**  

  High-performance open-source Zanzibar-inspired permissions database written in Go featuring the Zed schema language, CockroachDB/PostgreSQL/Spanner storage drivers, and Zookie consistency tokens.



- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com)**  

  CNCF graduated general-purpose policy-as-code engine utilizing the declarative **Rego** language to evaluate fine-grained ABAC/RBAC data and API authorization policies anywhere.



- **[Cerbos (`cerbos/cerbos`)](https://github.com)**  

  Stateless, self-hosted open-source authorization engine written in Go evaluating human-readable YAML resource, principal, and derived-role policies with built-in test suites and audit logging.



- **[Cedar (`cedar-policy/cedar`)](https://github.com)**  

  Fast, formally verified open-source authorization policy language and evaluation engine created by AWS in Rust—designed for expressive, analyzable RBAC and ABAC permission rules.



- **[Ory Keto (`ory/keto`)](https://github.com)**  

  Cloud-native open-source implementation of Google Zanzibar written in Go providing gRPC/REST APIs for relation tuples, permission expansion trees, and multi-tenant ReBAC hierarchies.



- **[Permify (`Permify/permify`)](https://github.com)**  

  Modern open-source Google Zanzibar authorization service written in Go uniting entity-relationship modeling, attribute conditions (ABAC + ReBAC), and PostgreSQL storage.



- **[Casbin (`casbin/casbin`)](https://github.com)**  

  Ubiquitous open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, Rust, and .NET with dozens of database policy adapters.



- **[Apache Ranger (`apache/ranger`)](https://github.com)**  

  Industry-standard open-source big-data security framework enforcing centralized row-level filtering, dynamic column masking, and tag-based policies across Trino, Presto, Spark, Hive, and Kafka.



- **[OPAL (`permitio/opal` - Open Policy Administration Layer)](https://github.com)**  

  Open-source real-time policy and data administration plane keeping distributed OPA and Cedar instances synchronized with Git policy repositories and live application data streams.



- **[PostgreSQL Row-Level Security (`RLS`) & PostgreSQL Anonymizer (`dalibo/postgresql_anonymizer`)](https://github.com)**  

  Native database-enforced row filtering (`CREATE POLICY`) paired with Dalibo's open-source dynamic and static data masking extension (`anon`) for transparent column-level PII obfuscation.



- **[Teleport (`gravitational/teleport`)](https://github.com)**  

  Enterprise open-source Zero-Trust Infrastructure Access and Just-in-Time (JIT) access request platform (Opal Security / Cyral alternative) enforcing short-lived database/SSH certificates, Slack access approvals, and full query audit logs.



- **[Keycloak (`keycloak/keycloak`) & Authentik (`goauthentik/authentik`)](https://github.com)**  

  Leading open-source Identity Providers supplying fine-grained OAuth2/UMA authorization services, dynamic user attributes/claims, and group hierarchies to downstream policy engines.



- **[Kroxylicious (`kroxylicious/kroxylicious`)](https://github.com)**  

  Extensible open-source Apache Kafka protocol proxy enforcing topic/record-level envelope encryption, multi-tenant virtual clusters, and fine-grained stream access controls.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer enforcing dynamic row-level security (`queryRewrite`) and member-level visibility rules across BI dashboards and AI data agents.



- **[Apache Polaris (`apache/polaris`) & Lakekeeper (`lakekeeper/lakekeeper`)](https://github.com)**  

  Open-source Apache Iceberg REST catalogs written in Java and Rust implementing fine-grained table/namespace RBAC, credential vending, and OpenFGA integration for lakehouse data.



- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  

  CNCF open-source asset and identity relationship graph (Veza authorization-graph alternative) mapping effective IAM permissions across cloud accounts, databases, and Kubernetes into Neo4j.



- **[Vault / OpenBao (`openbao/openbao` - Transform & Transit Secrets Engines)](https://github.com)**  

  Open-source encryption-as-a-service and tokenization engine enabling field-level Format-Preserving Encryption (FPE) and cryptographic column protection in databases.



- **[Kyverno (`kyverno/kyverno`)](https://github.com)**  

  CNCF graduated Kubernetes-native policy engine validating, mutating, and generating fine-grained workload and data-volume access policies via declarative YAML.



- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**
