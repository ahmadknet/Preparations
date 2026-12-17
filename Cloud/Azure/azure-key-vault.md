# Azure Key Vault

**Azure Key Vault** is a cloud-based service from Microsoft used to securely store, manage, and control access to sensitive application data—such as passwords, API keys, encryption keys, and SSL/TLS certificates. Instead of hardcoding sensitive information directly into application code or configuration files, apps retrieve it dynamically via secure URIs.

## Core Capabilities

* **Secrets Management.** Securely stores and controls access to tokens, passwords, certificates, API keys, and database connection strings (up to 25 KB each).
* **Key Management.** Creates and controls cryptographic keys used to encrypt your data. Microsoft cannot see or extract these keys.
* **Certificate Management.** Simplifies provisioning, managing, and deploying public and private SSL/TLS certificates, including automated renewal.

## Service Tiers & Containers

Azure Key Vault organizes data into two types of containers across different security tiers:

| Option | Protection Level | Best For |
| :--- | :--- | :--- |
| **Vaults (Standard Tier)** | Software-protected keys | General applications, dev/test environments, and everyday secret management. |
| **Vaults (Premium Tier)** | Hardware Security Module (HSM)-protected keys (FIPS 140-3 Level 3) | Production workloads requiring hardware-backed key protection. |
| **Managed HSM Pools** | Single-tenant, dedicated HSM-backed keys (FIPS 140-3 Level 3) | Strict compliance and regulatory workloads requiring complete hardware isolation. |

## Security & Access Control

* **Authentication & Authorization.** Access is authenticated through **Microsoft Entra ID** and authorized using either **Azure Role-Based Access Control (RBAC)** (recommended) or legacy Key Vault access policies. Using **Managed Identities** lets Azure services access the vault without storing any credentials in code.
* **Data Protection.** Includes **Soft Delete** (retains deleted objects for 7 to 90 days) and **Purge Protection** to prevent accidental or malicious permanent deletion.
* **Auditing & Monitoring.** Integrates with Azure Monitor and SIEM tools to log every access request and change.
