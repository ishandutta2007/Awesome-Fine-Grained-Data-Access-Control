<p align="center">
  <img src="assets/banner.svg" alt="Awesome Fine-Grained Data Access Control Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Fine-Grained Data Access Control

> **Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
> *Focused on Fine-Grained Authorization (FGA / ReBAC / ABAC / RBAC), Google Zanzibar-Inspired Relationship Engines, Policy-as-Code (Rego/Cedar), Dynamic Data Masking & Row/Column-Level Database Security, and Just-in-Time (JIT) Privileged Access.*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Fine-Grained Data Access Control**. These authorization engines, policy decision points (PDPs), data security governance planes, and database proxies enforce attribute-based (ABAC), relationship-based (ReBAC), and role-based (RBAC) policies at runtime—controlling exactly which user, microservice, or AI agent can read or mutate specific rows, columns, files, or API fields.

**Keywords:** `fine-grained authorization`, `ReBAC`, `ABAC`, `RBAC`, `Google Zanzibar`, `policy-as-code`, `row-level security`, `column masking`, `data access governance`, `JIT privileged access`, `OpenFGA`, `SpiceDB`, `OPA`, `Cedar`.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global **Fine-Grained Authorization (FGA) / Authorization-as-a-Service** market is valued at roughly **$2.3B–$2.6B** (2025–2026) and projected to reach ~$7B by the early 2030s (~17–18% CAGR), while the broader **Enterprise Data Access Governance** market sits at **$4.6B–$6.1B+** (~16–21% CAGR).
- **Market Structure:** The sector is **moderately fragmented (low-to-medium concentration)** rather than winner-take-all. Cloud hyperscalers, legacy IAM incumbents, and specialized open-source/developer-first startups (ReBAC, policy-as-code, and AI-agent security) coexist, with no single vendor holding a monopoly.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🔓 Open-Source GitHub Projects

*(Sorted by GitHub_Stars descending)*

- **[Casbin (`casbin/casbin`)](https://github.com/casbin/casbin)** <a href="https://github.com/casbin/casbin/stargazers"><img src="https://img.shields.io/github/stars/casbin/casbin?style=social&color=white" alt="GitHub_Stars"/></a>  
  Ubiquitous open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, Rust, and .NET with dozens of database policy adapters.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** <a href="https://github.com/gravitational/teleport/stargazers"><img src="https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white" alt="GitHub_Stars"/></a>  
  Identity-native infrastructure access platform providing Just-in-Time (JIT) privileged access, short-lived certificates, and fine-grained RBAC/session recording for databases, Kubernetes, and SSH.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** <a href="https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF graduated general-purpose policy-as-code engine utilizing the declarative **Rego** language to evaluate fine-grained ABAC/RBAC data and API authorization policies anywhere.

- **[SpiceDB (`authzed/spicedb`)](https://github.com/authzed/spicedb)** <a href="https://github.com/authzed/spicedb/stargazers"><img src="https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance open-source Zanzibar-inspired permissions database written in Go featuring the Zed schema language, CockroachDB/PostgreSQL/Spanner storage drivers, and Zookie consistency tokens.

- **[OpenFGA (`openfga/openfga`)](https://github.com/openfga/openfga)** <a href="https://github.com/openfga/openfga/stargazers"><img src="https://img.shields.io/github/stars/openfga/openfga?style=social&color=white" alt="GitHub_Stars"/></a>  
  Flagship CNCF open-source Google Zanzibar-inspired Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta—providing expressive DSL modeling, SDKs, and sub-10ms authorization checks.

- **[Kyverno (`kyverno/kyverno`)](https://github.com/kyverno/kyverno)** <a href="https://github.com/kyverno/kyverno/stargazers"><img src="https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF graduated Kubernetes-native policy engine validating, mutating, and generating fine-grained workload and data-volume access policies via declarative YAML.

- **[ProxySQL (`sysown/proxysql`)](https://github.com/sysown/proxysql)** <a href="https://github.com/sysown/proxysql/stargazers"><img src="https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance open-source MySQL/MariaDB proxy supporting query-level routing, firewalling, and fine-grained SQL access control rules.

- **[Permify (`Permify/permify`)](https://github.com/Permify/permify)** <a href="https://github.com/Permify/permify/stargazers"><img src="https://img.shields.io/github/stars/Permify/permify?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern open-source Google Zanzibar authorization service written in Go uniting entity-relationship modeling, attribute conditions (ABAC + ReBAC), and PostgreSQL storage.

- **[Ory Keto (`ory/keto`)](https://github.com/ory/keto)** <a href="https://github.com/ory/keto/stargazers"><img src="https://img.shields.io/github/stars/ory/keto?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native open-source implementation of Google Zanzibar written in Go providing gRPC/REST APIs for relation tuples, permission expansion trees, and multi-tenant ReBAC hierarchies.

- **[Cerbos (`cerbos/cerbos`)](https://github.com/cerbos/cerbos)** <a href="https://github.com/cerbos/cerbos/stargazers"><img src="https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white" alt="GitHub_Stars"/></a>  
  Stateless, self-hosted open-source authorization engine written in Go evaluating human-readable YAML resource, principal, and derived-role policies with built-in test suites and audit logging.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** <a href="https://github.com/openbao/openbao/stargazers"><img src="https://img.shields.io/github/stars/openbao/openbao?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source encryption-as-a-service and tokenization engine enabling field-level Format-Preserving Encryption (FPE) and cryptographic column protection in databases.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** <a href="https://github.com/microsoft/presidio/stargazers"><img src="https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source PII detection, anonymization, and dynamic data masking SDK for text, images, and structured data pipelines.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** <a href="https://github.com/cartography-cncf/cartography/stargazers"><img src="https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF open-source asset and identity relationship graph (Veza authorization-graph alternative) mapping effective IAM permissions across cloud accounts, databases, and Kubernetes into Neo4j.

- **[Cedar (`cedar-policy/cedar`)](https://github.com/cedar-policy/cedar)** <a href="https://github.com/cedar-policy/cedar/stargazers"><img src="https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, formally verified open-source authorization policy language and evaluation engine created by AWS in Rust—designed for expressive, analyzable RBAC and ABAC permission rules.

- **[Apache Ranger (`apache/ranger`)](https://github.com/apache/ranger)** <a href="https://github.com/apache/ranger/stargazers"><img src="https://img.shields.io/github/stars/apache/ranger?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade open-source framework enabling centralized row-level filtering, column masking, and tag-based access control across Hadoop, Spark, Hive, Trino, and Kafka.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** <a href="https://github.com/apache/polaris/stargazers"><img src="https://img.shields.io/github/stars/apache/polaris?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Iceberg-native catalog implementing fine-grained RBAC and credential vending for multi-engine data lakehouse tables.

- **[Lakekeeper (`lakekeeper/lakekeeper`)](https://github.com/lakekeeper/lakekeeper)** <a href="https://github.com/lakekeeper/lakekeeper/stargazers"><img src="https://img.shields.io/github/stars/lakekeeper/lakekeeper?style=social&color=white" alt="GitHub_Stars"/></a>  
  Rust-based Apache Iceberg REST catalog with built-in OpenFGA integration for fine-grained lakehouse table and namespace authorization.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Fine-Grained-Data-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Fine-Grained-Data-Access-Control&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Fine-Grained Data Access Control**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, platform, and data engineering teams
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, concise, and link to official sites or repositories.

## ⚠️ Disclaimer

This list is provided for informational purposes only. Pricing, free tier limits, and company valuations/revenues are based on publicly available information and may change over time.
# Awesome-Fine-Grained-Data-Access-Control

