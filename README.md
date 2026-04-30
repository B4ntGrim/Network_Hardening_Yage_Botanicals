# Network_Hardening_Yage_Botanicals
Network modernization and cloud migration proposal for Yagé Botanicals, prepared by 0x2A Security. Covers a five-step remediation plan addressing asset inventory, firewall renewal, hybrid cloud migration, MDR deployment, and IT governance to meet acquisition-readiness standards.
# Network Hardening — Yagé Botanicals Cloud Migration Proposal

**Analyst:** Samuel Weiss
**Organization:** 0x2A Security
**Date:** March 30, 2026
**Client:** Yagé Botanicals

---

## Overview

This project delivers a **Network Modernization and Cloud Migration Proposal** for Yagé Botanicals, a company preparing for acquisition. The proposal addresses critical cybersecurity deficiencies — including an expired firewall, unmanaged Wi-Fi, and undocumented server infrastructure — and maps a five-step path to modernized, defensible IT operations that meet prospective buyer expectations.

---

## Files

| File | Description |
|------|-------------|
| `_NETWORK_HARDENING__Yagé_Botanicals_Network_Modernization_Proposal__Samuel_Weiss_.docx` | Full cloud migration and network hardening proposal covering asset inventory, security controls, migration strategy, monitoring, and governance |

---

## Scope

- **Target Organization:** Yagé Botanicals (small-to-medium business, pre-acquisition)
- **Current Environment:** Central office servers, RODCs, endpoint devices; no centralized CMDB; expired UTM firewall; unmanaged Wi-Fi
- **Key Risk Drivers:** Acquisition readiness, undocumented infrastructure, absence of basic cyber hygiene

---

## Five-Step Modernization Plan

### Step 1 — Identify Assets
Establish a centralized asset inventory using automated network discovery and manual validation. Catalog critical systems (servers, RODCs, endpoints) and classify data assets (customer records, accounting, inventory) by sensitivity and business impact.

### Step 2 — Implement Basic Security Measures
- Renew or replace the expired UTM firewall with intrusion prevention and traffic inspection
- Standardize endpoint security through centralized patch management and EDR
- Introduce network segmentation separating corporate systems from employee Wi-Fi
- Strengthen identity controls with account audits and MFA for privileged access

### Step 3 — Strategize the Migration
- Adopt a **phased hybrid cloud migration** approach to minimize operational disruption
- Upgrade internet services and introduce SD-WAN to address bandwidth limitations across distributed sites
- Migrate file storage, backups, and business applications incrementally to cloud infrastructure
- Extend Active Directory into a hybrid identity model integrating cloud-based authentication

### Step 4 — Establish Ongoing Security Monitoring
- Deploy a **Managed Detection and Response (MDR)** provider for continuous monitoring of endpoints, network activity, and cloud environments
- Integrate basic NOC functionality for uptime visibility across critical and newly migrated systems
- Introduce automated response mechanisms for rapid threat containment (light SOAR capability)

### Step 5 — Stabilize Ongoing Business Operations
- Implement formal IT governance: acceptable use, access control, and incident response policies
- Introduce structured change and configuration management processes
- Formalize backup and disaster recovery with defined RTO/RPO and routine testing
- Establish vendor management practices and cybersecurity awareness training for employees

---

## Business Alignment

All recommendations are tied directly to **acquisition readiness**:
- Replace informal "honor system" operations with auditable, documented processes
- Eliminate undocumented server sprawl and reduce legacy hardware dependency
- Deliver a predictable, secure operating environment that builds external buyer confidence

---

## GitHub Description

> Network modernization and cloud migration proposal for Yagé Botanicals, prepared by 0x2A Security. Covers a five-step remediation plan addressing asset inventory, firewall renewal, hybrid cloud migration, MDR deployment, and IT governance to meet acquisition-readiness standards.
