# NovaRetail | Cyber Risk Advisory

**Personal GRC & cybersecurity project · Nov–Dec 2026**

A controlled e-commerce lab assessing technical security, business risk and selected NIST CSF 2.0 outcomes. NovaRetail is a fictional SME; no real customer or payment data is used.

[Advisory report (PDF)](Final_Advisory_Report.pdf) · [Risk & control review (Excel)](03_Treatment_and_Retest/Risk_and_Control_Review.xlsx) · [Incident response report (PDF)](04_Incident_Response/Incident_Response_Report.pdf)

## Scope and architecture

```mermaid
flowchart TB
  subgraph VM[Ubuntu VM / VirtualBox]
    B[Local browser] -->|HTTPS 8443| W[WordPress / WooCommerce]
    W -->|TLS 1.3 observed in PHP CLI| DB[(MariaDB)]
    W -. archive .-> BK[Local backup]
    DB -. SQL dump .-> BK
    F[UFW default-deny inbound] -. host filtering .- W
  end
```

Web ports are bound to loopback; MariaDB is not published at sampled checks. Tools: Nmap, Lynis, Trivy, Docker Compose, Linux, OpenSSL, UFW, WP 2FA, WP Activity Log and Excel.

## Work completed

| Assessment | Risk & governance | Treatment |
|---|---|---|
| 18 assets | 23 risk scenarios | MFA, UFW, audit logging |
| 42 control tests | 42 selected CSF outcomes | HTTPS and database TLS |
| 24 findings / evidence gaps | 8 draft policies, 32 requirements | Backup/restore and incident exercise |

## Observed results

| Control | Recorded outcome |
|---|---|
| Ubuntu patching | 124 → 0 pending packages at RT-05 |
| Lynis | 61 → 66; warnings 1 → 0 |
| MFA | Challenge displayed; invalid code rejected |
| TLS | Browser-facing curl verification; TLS 1.3 in WordPress PHP CLI DB session |
| Recovery | SQL restore counts matched; daily backup timer configured |
| Incident response | 3 failed logins followed by a success; 2 sessions revoked; 5 orders retained |

## Deliverables

| Stage | Documents |
|---|---|
| 01 Assessment | [Scope](01_Assessment/Scope.md) · [Asset inventory](01_Assessment/Asset_Inventory.csv) · [Findings](01_Assessment/Security_Findings.csv) |
| 02 Risk & governance | [CSF gaps and follow-up](02_Risk_and_Governance/CSF_Gap_Analysis.csv) · [Policies](02_Risk_and_Governance/Security_Policies.csv) · [Risk mapping](02_Risk_and_Governance/Risk_Mapping.csv) |
| 03 Treatment & retest | [Risk & control workbook](03_Treatment_and_Retest/Risk_and_Control_Review.xlsx) |
| 04 Incident response | [Exercise report](04_Incident_Response/Incident_Response_Report.pdf) · [Evidence excerpt](04_Incident_Response/INC-001_Evidence.txt) |
| 05 Evidence | [Evidence index](05_Evidence/Evidence_Index.csv) |

## Limitations and next priorities

Baseline risk distribution: 7 High, 14 Medium, 2 Low. Proposed post-treatment review: 3 High, 17 Medium, 3 Low. Scores are estimates, not approved residual risk. Open items include container CVE triage/rescan, CPU/RAM limits, Docker log rotation, off-VM backup/full recovery, browser trust, negative DB transport test and automated alerting. The final live retest remains pending. Policies are drafts; no certification or real client engagement is claimed. Raw logs, credentials and account-level screenshots are excluded from the public repository.

**References:** [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) · [NIST SP 800-30 Rev.1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) · [NIST SP 1301](https://csrc.nist.gov/pubs/sp/1301/final) · [NIST SP 800-61 Rev.3](https://csrc.nist.gov/pubs/sp/800/61/r3/final).
