# Awesome-SAAS-Data-Security-Protection

## Top SaaS Data Security & Protection Ecosystem

---

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**

*Focused on SaaS Backup & Disaster Recovery, SaaS Security Posture Management (SSPM), Data Loss Prevention (DLP), PII Detection & Redaction, OAuth/Third-Party App Governance & Immutable Vaults*

**Last updated: December 2026**

---

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-SAAS-Data-Security-Protection?style=flat-square&logo=github&color=gold" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-SAAS-Data-Security-Protection?style=flat-square&logo=github&color=blue" alt="Forks" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-SAAS-Data-Security-Protection?style=flat-square&color=green" alt="License" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-SAAS-Data-Security-Protection?style=flat-square&color=orange" alt="Last Commit" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

---

![Banner](assets/banner.svg)

---

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS Data Security & Protection**. These systems protect critical SaaS data across Salesforce, Microsoft 365, Google Workspace, Slack, GitHub, and ServiceNow—combining automated SaaS backup and ransomware recovery, SaaS Security Posture Management (SSPM), Data Loss Prevention (DLP), PII discovery/masking, and third-party OAuth app governance.

**Examples** include Palantir SaaS Data Protection, Own Company (OwnBackup by Salesforce), Rubrik, Cohesity, Veeam Data Cloud, Druva, Nightfall AI, Obsidian Security, AppOmni, and Valence Security (the category leaders).

**Open-source emphasis**: Dedicated commercial SSPM and SaaS backup platforms rely on proprietary vendor connectors, so this section is heavily expanded with every major active open-source project for SaaS/API security posture scanners, deduplicated encrypted backup engines, PII detection & DLP redaction frameworks, SaaS data extraction/archival pipelines, and OAuth/identity graph auditors — ideal for cloud security architects, DevSecOps engineers, data governance teams, and IT administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Star History](#star-history)
- [Support](#support)
- [Disclaimer](#disclaimer)

---

## Sector Overview & Market Dynamics

The **SaaS Data Security & Protection market** is estimated at **$12–15 billion in 2024** (encompassing SaaS Backup/DR, SSPM, DLP, and CASB), projected to reach **$30+ billion by 2029** (CAGR ~18–20%). The sector is **moderately concentrated** at the top (top 5 vendors control ~55–60% of enterprise spend) but features a **long tail of specialized players** in DLP, PII detection, and OAuth governance—creating a dynamic where large platforms acquire best-of-breed tools while open-source alternatives gain traction for cost-sensitive and customizable deployments.

---

## SaaS/Hosted Platforms

| # | Product | Category | Starting Price (USD) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Links |
|---|---------|----------|---------------------|--------------------------|-----------------------------------|-------|
| 1 | **Palantir Foundry** (Data Protection & Security Governance) | SSPM / Data Governance / Access Control | **~$150,000+/year** (enterprise minimum, ~$500–$1,000/user/mo at scale) | **14-day free trial** (sandbox environment, up to 5 users, limited data volume) | **$50B+ valuation** (NYSE: PLTR); FY2023 Revenue: **$2.23B** | [Website](https://palantir.com) • [Pricing](https://palantir.com/platforms/foundry) |
| 2 | **Rubrik Security Cloud** (SaaS Data Protection) | SaaS Backup & Cyber Recovery | **~$2,500/month** (starting tier: 500 GB protected, M365 + Salesforce) | **30-day free trial** (full features, up to 1 TB protected data, 50 users) | **$6.5B valuation** (NYSE: RBRK); FY2024 Revenue: **$650M+** | [Website](https://rubrik.com) • [Pricing](https://rubrik.com/pricing) |
| 3 | **Cohesity Data Cloud** | SaaS Backup / Cyber Vaulting / Threat Detection | **~$3,000/month** (starting: 1 TB protected, M365 + Salesforce) | **30-day free trial** (full platform, up to 2 TB, 100 users) | **$3.5B+ valuation** (private); FY2024 Revenue: **~$600M** | [Website](https://cohesity.com) • [Pricing](https://cohesity.com/pricing) |
| 4 | **Veeam Data Cloud** | BaaS / Ransomware-proof Backup | **$4.50/user/month** (M365 Backup) / **$8/user/mo** (M365 + Salesforce) | **30-day free trial** (unlimited users, full features, up to 1 TB) | **$5B+ valuation** (private); FY2024 Revenue: **~$1.5B** | [Website](https://veeam.com) • [Pricing](https://veeam.com/data-cloud-pricing) |
| 5 | **Druva Data Security Cloud** | SaaS Backup / Cyber Resilience / eDiscovery | **$3.50/user/month** (M365) / **$6/user/mo** (M365 + Google Workspace + Slack + Salesforce) | **30-day free trial** (full features, up to 50 users, 500 GB) | **$2.5B+ valuation** (private); FY2024 Revenue: **~$200M** | [Website](https://druva.com) • [Pricing](https://druva.com/pricing) |
| 6 | **Own Company** (OwnBackup, by Salesforce) | SaaS Backup / Archiving / Data Security | **$3/user/month** (Salesforce Backup) / **$6/user/mo** (Full Suite: Backup + Archive + Security) | **14-day free trial** (full features, up to 10 users, 1 GB data) | **Acquired by Salesforce for $1.9B** (2024); Pre-acq Revenue: **~$150M** | [Website](https://owndata.com) • [Pricing](https://owndata.com/pricing) |
| 7 | **Nightfall AI** | Cloud-Native DLP / PII Detection / GenAI Protection | **$2/user/month** (Starter: Slack + Google Drive + GitHub) / **$5/user/mo** (Pro: +Jira, Confluence, GenAI) | **14-day free trial** (full Pro features, up to 20 users, 100 GB scan) | **$600M+ valuation** (Series C); ARR: **~$30M+** | [Website](https://nightfall.ai) • [Pricing](https://nightfall.ai/pricing) |
| 8 | **Obsidian Security** | SSPM / SaaS Threat Detection / OAuth Governance | **~$1.50/user/month** (M365) / **$3/user/mo** (Multi-SaaS: M365, Slack, Salesforce, GitHub) | **30-day free trial** (full features, up to 100 users, 5 SaaS apps) | **$800M+ valuation** (Series C); ARR: **~$40M+** | [Website](https://obsidiansecurity.com) • [Pricing](https://obsidiansecurity.com/pricing) |
| 9 | **AppOmni** | Enterprise SSPM / Config Scanning / Third-Party App Governance | **~$2/user/month** (Essentials: M365 + Salesforce) / **$5/user/mo** (Enterprise: +ServiceNow, Workday, Slack) | **30-day free trial** (Essentials tier, up to 50 users, 3 SaaS apps) | **$1.2B+ valuation** (Series C); ARR: **~$50M+** | [Website](https://appomni.com) • [Pricing](https://appomni.com/pricing) |
| 10 | **Valence Security** | SaaS-to-SaaS Supply Chain / OAuth Risk / Shadow IT | **~$1/user/month** (Starter: M365 + Google + GitHub) / **$3/user/mo** (Pro: +Slack, Salesforce, Okta, remediation) | **30-day free trial** (Pro features, up to 200 users, unlimited SaaS apps) | **$300M+ valuation** (Series B); ARR: **~$15M+** | [Website](https://valencesecurity.com) • [Pricing](https://valencesecurity.com/pricing) |

> **Note**: Pricing is based on publicly available 2024–2025 data. Enterprise deals are typically negotiated (volume discounts, multi-year commitments). "Starting Price" reflects the lowest generally available tier for a new customer. Free tiers are time-limited trials unless noted otherwise. Company valuations/revenues are from latest public disclosures (PitchBook, Crunchbase, S-1 filings, press releases).

---

## Open-Source GitHub Projects

| GitHub_Stars | Project | Category | Description | License |
|-------|---------|----------|-------------|---------|
| [![Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers) | **[Airbyte](https://github.com/airbytehq/airbyte)** (`airbytehq/airbyte`) | Data Integration / ELT / SaaS Backup | Leading open-source data integration platform with 500+ connectors (Salesforce, HubSpot, Zendesk, Jira, Stripe, Slack) enabling automated incremental backups of SaaS records into owned databases or S3. | MIT |
| [![Stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers) | **[Restic](https://github.com/restic/restic)** (`restic/restic`) | Encrypted Backup / Deduplication | Fast, secure, deduplicated open-source backup program providing end-to-end AES-256 encrypted snapshots to immutable S3-compatible object storage for self-hosted SaaS data archives. | BSD-2-Clause |
| [![Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers) | **[Rclone](https://github.com/rclone/rclone)** (`rclone/rclone`) | Cloud Sync / Backup / Encryption | Indispensable open-source cloud storage sync and backup CLI supporting 70+ SaaS/cloud storage APIs (Google Drive, OneDrive, SharePoint, Box, Dropbox) with `rclone crypt` client-side encryption. | MIT |
| [![Stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers) | **[Kopia](https://github.com/kopia/kopia)** (`kopia/kopia`) | Backup / Restore / Encryption | Cross-platform open-source backup and restore tool featuring fast incremental snapshots, client-side encryption, compression, and retention policies for backing up extracted SaaS datasets. | Apache-2.0 |
| [![Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) | **[Prowler](https://github.com/prowler-cloud/prowler)** (`prowler-cloud/prowler`) | SSPM / Security Posture / Compliance | Flagship open-source security posture management scanner featuring dedicated SaaS Security Posture Management (SSPM) checks for Microsoft 365, Google Workspace, and GitHub alongside cloud infrastructure. | Apache-2.0 |
| [![Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) | **[Steampipe](https://github.com/turbot/steampipe)** (`turbot/steampipe`) | SQL-based SaaS Audit / Live Query | Open-source zero-ETL SQL engine enabling security teams to audit live SaaS configurations, external file shares, and user permissions across 140+ plugins (Google Workspace, Microsoft 365, Slack, Okta, GitHub). | Apache-2.0 |
| [![Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers) | **[CloudQuery](https://github.com/cloudquery/cloudquery)** (`cloudquery/cloudquery`) | ELT / SaaS Metadata Archival / SSPM Analytics | High-performance open-source ELT framework written in Go that extracts and archives SaaS metadata, records, and security configurations into SQL/Parquet data lakes for backup and SSPM analytics. | Apache-2.0 |
| [![Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers) | **[Microsoft Presidio](https://github.com/microsoft/presidio)** (`microsoft/presidio`) | PII Detection / De-identification / DLP SDK | Industry-standard open-source Data Protection and De-identification SDK using NLP and pattern recognizers to detect, classify, and anonymize PII/PHI across SaaS text, documents, and logs. | MIT |
| [![Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers) | **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** (`trufflesecurity/trufflehog`) | Secret Scanning / Credential Detection | Comprehensive open-source secret scanner capable of auditing Slack workspaces, Confluence pages, Jira tickets, Git repositories, and S3 buckets for leaked API tokens and credentials. | MIT |
| [![Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers) | **[Cartography](https://github.com/cartography-cncf/cartography)** (`cartography-cncf/cartography`) | Identity Graph / OAuth Mapping / SaaS Exposure | CNCF open-source asset and identity graph tool consolidating SaaS identities, OAuth apps, and permissions (Okta, Google Workspace, GitHub) into Neo4j to map SaaS-to-SaaS exposure paths. | Apache-2.0 |
| [![Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) | **[Wazuh](https://github.com/wazuh/wazuh)** (`wazuh/wazuh`) | XDR / SIEM / SaaS Log Ingestion | Unified open-source XDR and SIEM platform featuring native integrations to ingest and alert on Microsoft 365, Google Workspace, GitHub, and Box security audit logs. | GPL-2.0 |
| [![Stars](https://img.shields.io/github/stars/nextcloud/server?style=social&color=white)](https://github.com/nextcloud/server/stargazers) | **[Nextcloud Hub](https://github.com/nextcloud/server)** (`nextcloud/server`) | Self-Hosted Collaboration / DLP / E2E Encryption | Self-hosted content collaboration platform offering built-in File Access Control DLP rules, end-to-end encryption, ransomware recovery, and federated SaaS data ownership. | AGPL-3.0 |
| [![Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers) | **[n8n](https://github.com/n8n-io/n8n)** (`n8n-io/n8n`) | Workflow Automation / SaaS Export / OAuth Revocation | Fair-code/open-source workflow automation platform used to orchestrate scheduled SaaS data exports, alert on public file-sharing changes, and revoke risky OAuth grants. | Sustainable Use License |
| [![Stars](https://img.shields.io/github/stars/NangoHQ/nango?style=social&color=white)](https://github.com/NangoHQ/nango/stargazers) | **[Nango](https://github.com/NangoHQ/nango)** (`NangoHQ/nango`) | OAuth Infrastructure / API Sync / Token Management | Open-source unified OAuth and API sync infrastructure simplifying secure token lifecycle management, scoped permissions, and scheduled backups across 250+ SaaS APIs. | MIT |
| [![Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) | **[Vector](https://github.com/vectordotdev/vector)** (`vectordotdev/vector`) | Observability Pipeline / DLP Redaction / PII Scrubbing | Ultra-fast open-source observability and security pipeline written in Rust for intercepting, scrubbing/redacting sensitive PII (DLP), and routing SaaS webhook/audit streams. | MIT |
| [![Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | **[MinIO](https://github.com/minio/minio)** (`minio/minio`) | S3-Compatible Object Storage / WORM / Immutable Vault | High-performance S3-compatible object storage supporting immutable WORM (Write-Once-Read-Many) Object Lock buckets—ideal as a ransomware-proof air-gapped vault for SaaS backups. | AGPL-3.0 |
| [![Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) | **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** (`crowdsecurity/crowdsec`) | Collaborative Threat Detection / SaaS Log Analysis | Collaborative open-source threat detection engine capable of ingesting SaaS audit logs (Microsoft 365, Google Workspace, Okta) to detect credential stuffing and anomalous logins. | MIT |
| [![Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers) | **[dlt](https://github.com/dlt-hub/dlt)** (`dlt-hub/dlt`) | Python Data Pipeline / SaaS Extraction / Archival | Lightweight open-source Python library for building resilient SaaS data extraction and archival pipelines with schema evolution, incremental state, and Parquet/DuckDB/S3 outputs. | MIT |
| [![Stars](https://img.shields.io/github/stars/invictus-ir/Microsoft-Extractor-Suite?style=social&color=white)](https://github.com/invictus-ir/Microsoft-Extractor-Suite/stargazers) | **[Zeus / M365-Extractor Suite](https://github.com/invictus-ir/Microsoft-Extractor-Suite)** (`invictus-ir/Microsoft-Extractor-Suite`) | DFIR / M365 Audit / OAuth Collection | Open-source DFIR and security collection suite extracting audit logs, OAuth app consents, mailbox rules, and posture configurations from Microsoft 365 and Entra ID. | MIT |
| [![Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers) | **[Gitleaks](https://github.com/gitleaks/gitleaks)** (`gitleaks/gitleaks`) | Secret Scanning / CI/CD / API Key Prevention | Fast CI/CD and repository scanning preventing sensitive SaaS API keys and OAuth secrets from leaking into codebases. | MIT |
| [![Stars](https://img.shields.io/github/stars/rohitcoder/hawk-eye?style=social&color=white)](https://github.com/rohitcoder/hawk-eye/stargazers) | **[Hawk Eye](https://github.com/rohitcoder/hawk-eye)** (`rohitcoder/hawk-eye`) | PII Discovery / S3 & Database Scanning | Open-source PII and sensitive data discovery scanner designed to inspect S3 buckets, databases, filesystems, and SaaS exports for exposed personal and financial records. | MIT |
| [![Stars](https://img.shields.io/github/stars/Ed-X-Labs/pii-codex?style=social&color=white)](https://github.com/Ed-X-Labs/pii-codex/stargazers) | **[PII-Codex](https://github.com/Ed-X-Labs/pii-codex)** (`Ed-X-Labs/pii-codex`) | PII Detection / Redaction / Data Discovery | Open-source PII and sensitive data discovery framework for scanning SaaS exports, databases, and filesystems for exposed personal and financial records. | Apache-2.0 |

> **Stars_Counts are live** (badges link to each repo's stargazers page). Table sorted by GitHub_Stars descending (as of Dec 2026).

---

## How to Contribute

1. Fork the repository
2. Add your entry in the appropriate section (SaaS Platform or Open-Source Project)
3. Follow the existing format: table row for SaaS, badge + row for Open-Source
4. Keep descriptions factual, concise, and link to official sites
5. For SaaS: include verified pricing, free trial details, and company size metrics
6. For Open-Source: ensure the Stars_Badge uses the correct repo path
7. Submit a Pull Request

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SAAS-Data-Security-Protection&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SAAS-Data-Security-Protection&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SAAS-Data-Security-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SAAS-Data-Security-Protection&type=date&legend=top-left)

---

## Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your own discoveries
- 📢 **Sharing** with your team and network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list fresh, accurate, and growing! 🙏

---

## Disclaimer

This list is for informational purposes only. Inclusion does not imply endorsement. Pricing, features, and company metrics change frequently—always verify with vendors before making purchasing decisions. Open-source projects vary in maturity, maintenance status, and production readiness; evaluate thoroughly before deploying in critical environments.

---

*Last updated: December 2026 • Maintained by [@ishandutta2007](https://github.com/ishandutta2007)*
