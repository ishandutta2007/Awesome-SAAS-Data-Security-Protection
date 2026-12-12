# Awesome-SAAS-Data-Security-Protection

# Top SaaS Data Security & Protection Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on SaaS Backup & Disaster Recovery, SaaS Security Posture Management (SSPM), Data Loss Prevention (DLP), PII Detection & Redaction, OAuth/Third-Party App Governance & Immutable Vaults*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS Data Security & Protection**. These systems protect critical SaaS data across Salesforce, Microsoft 365, Google Workspace, Slack, GitHub, and ServiceNow—combining automated SaaS backup and ransomware recovery, SaaS Security Posture Management (SSPM), Data Loss Prevention (DLP), PII discovery/masking, and third-party OAuth app governance.

**Examples** include Palantir SaaS Data Protection, Own Company (OwnBackup by Salesforce), Rubrik, Cohesity, Veeam Data Cloud, Druva, Nightfall AI, Obsidian Security, AppOmni, and Valence Security (the category leaders).

**Open-source emphasis**: Dedicated commercial SSPM and SaaS backup platforms rely on proprietary vendor connectors, so this section is heavily expanded with every major active open-source project for SaaS/API security posture scanners, deduplicated encrypted backup engines, PII detection & DLP redaction frameworks, SaaS data extraction/archival pipelines, and OAuth/identity graph auditors — ideal for cloud security architects, DevSecOps engineers, data governance teams, and IT administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Data Protection & Security Governance)](https://palantir.com)**  
  Enterprise data security, granular purpose-based access control, lineage auditing, and encrypted data protection platform uniting SaaS and internal data estates.

- **[Own Company (OwnBackup, by Salesforce)](https://owndata.com)**  
  Leading SaaS data protection platform delivering automated backups, rapid point-in-time recovery, archiving, and proactive data security for Salesforce, ServiceNow, and Microsoft Dynamics.

- **[Rubrik Security Cloud (SaaS Data Protection)](https://rubrik.com)**  
  Zero-trust data security platform offering immutable, air-gapped backups, cyber recovery, and sensitive data discovery for Microsoft 365, Salesforce, Jira, and Atlassian Cloud.

- **[Cohesity Data Cloud](https://cohesity.com)**  
  AI-powered enterprise data security and management platform providing immutable SaaS backup, cyber vaulting, and threat detection for Microsoft 365 and Salesforce.

- **[Veeam Data Cloud](https://veeam.com)**  
  Cloud-native backup-as-a-service (BaaS) delivering ransomware-proof backup and granular recovery for Microsoft 365, Entra ID, and Salesforce environments.

- **[Druva Data Security Cloud](https://druva.com)**  
  100% SaaS cyber resilience platform protecting Microsoft 365, Google Workspace, Salesforce, and Slack with air-gapped immutable storage and legal hold eDiscovery.

- **[Nightfall AI](https://nightfall.ai)**  
  Cloud-native Data Loss Prevention (DLP) platform utilizing machine learning to detect, classify, and redact PII, PCI, PHI, and secrets across Slack, Google Drive, Jira, and GenAI tools.

- **[Obsidian Security](https://obsidiansecurity.com)**  
  Comprehensive SaaS Security Posture Management (SSPM) and SaaS threat detection platform monitoring user privileges, OAuth integrations, and anomalous SaaS activity.

- **[AppOmni](https://appomni.com)**  
  Enterprise SSPM platform continuously scanning SaaS configurations, data exposure permissions, and third-party app connections across Salesforce, Microsoft 365, ServiceNow, and Workday.

- **[Valence Security](https://valencesecurity.com)**  
  SaaS security platform focused on SaaS-to-SaaS supply chain risks, over-privileged OAuth tokens, shadow integrations, and automated posture remediation.

## Open-Source GitHub Projects

- **[Prowler (`prowler-cloud/prowler`)](https://github.com)**  
  Flagship open-source security posture management scanner featuring dedicated SaaS Security Posture Management (SSPM) checks for Microsoft 365, Google Workspace, and GitHub alongside cloud infrastructure.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Open-source zero-ETL SQL engine enabling security teams to audit live SaaS configurations, external file shares, and user permissions across 140+ plugins (Google Workspace, Microsoft 365, Slack, Okta, GitHub).

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  High-performance open-source ELT framework written in Go that extracts and archives SaaS metadata, records, and security configurations into SQL/Parquet data lakes for backup and SSPM analytics.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  
  Industry-standard open-source Data Protection and De-identification SDK using NLP and pattern recognizers to detect, classify, and anonymize PII/PHI across SaaS text, documents, and logs.

- **[Hawk Eye (`rohitcoder/hawk-eye`) & PII-Codex (`Ed-X-Labs/pii-codex`)](https://github.com)**  
  Open-source PII and sensitive data discovery scanners designed to inspect S3 buckets, databases, filesystems, and SaaS exports for exposed personal and financial records.

- **[Restic (`restic/restic`)](https://github.com)**  
  Fast, secure, deduplicated open-source backup program providing end-to-end AES-256 encrypted snapshots to immutable S3-compatible object storage for self-hosted SaaS data archives.

- **[Kopia (`kopia/kopia`)](https://github.com)**  
  Cross-platform open-source backup and restore tool featuring fast incremental snapshots, client-side encryption, compression, and retention policies for backing up extracted SaaS datasets.

- **[Rclone (`rclone/rclone`)](https://github.com)**  
  Indispensable open-source cloud storage sync and backup CLI supporting 70+ SaaS/cloud storage APIs (Google Drive, OneDrive, SharePoint, Box, Dropbox) with `rclone crypt` client-side encryption.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  Leading open-source data integration platform with 500+ connectors (Salesforce, HubSpot, Zendesk, Jira, Stripe, Slack) enabling automated incremental backups of SaaS records into owned databases or S3.

- **[dlt (`dlt-hub/dlt`)](https://github.com)**  
  Lightweight open-source Python library for building resilient SaaS data extraction and archival pipelines with schema evolution, incremental state, and Parquet/DuckDB/S3 outputs.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF open-source asset and identity graph tool consolidating SaaS identities, OAuth apps, and permissions (Okta, Google Workspace, GitHub) into Neo4j to map SaaS-to-SaaS exposure paths.

- **[Zeus / M365-Extractor & Google Workspace Audit Tools (`invictus-ir/Microsoft-Extractor-Suite`)](https://github.com)**  
  Open-source DFIR and security collection suite extracting audit logs, OAuth app consents, mailbox rules, and posture configurations from Microsoft 365 and Entra ID.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  
  Collaborative open-source threat detection engine capable of ingesting SaaS audit logs (Microsoft 365, Google Workspace, Okta) to detect credential stuffing and anomalous logins.

- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  
  Unified open-source XDR and SIEM platform featuring native integrations to ingest and alert on Microsoft 365, Google Workspace, GitHub, and Box security audit logs.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  Ultra-fast open-source observability and security pipeline written in Rust for intercepting, scrubbing/redacting sensitive PII (DLP), and routing SaaS webhook/audit streams.

- **[MinIO (with Object Lock / WORM)](https://github.com)**  
  High-performance S3-compatible object storage supporting immutable WORM (Write-Once-Read-Many) Object Lock buckets—ideal as a ransomware-proof air-gapped vault for SaaS backups.

- **[Nextcloud Hub (`nextcloud/server`)](https://github.com)**  
  Self-hosted content collaboration platform offering built-in File Access Control DLP rules, end-to-end encryption, ransomware recovery, and federated SaaS data ownership.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com)**  
  Comprehensive open-source secret scanner capable of auditing Slack workspaces, Confluence pages, Jira tickets, Git repositories, and S3 buckets for leaked API tokens and credentials.

- **[Nango (`NangoHQ/nango`)](https://github.com)**  
  Open-source unified OAuth and API sync infrastructure simplifying secure token lifecycle management, scoped permissions, and scheduled backups across 250+ SaaS APIs.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation platform used to orchestrate scheduled SaaS data exports, alert on public file-sharing changes, and revoke risky OAuth grants.

### Additional Strong Open-Source Options

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com)** for fast CI/CD and repository scanning preventing sensitive SaaS API keys and OAuth secrets from leaking into codebases.
