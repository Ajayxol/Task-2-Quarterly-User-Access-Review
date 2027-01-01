# Task 2: Quarterly User Access Review — Ghatpath Coach Lines (fictional)

![Review Date](https://img.shields.io/badge/Review%20Date-30%20Nov%202026-blue)
![Findings](https://img.shields.io/badge/Findings-8%20Total-orange)
![Critical](https://img.shields.io/badge/Critical-1-red)
![High](https://img.shields.io/badge/High-7-yellow)
![Scope](https://img.shields.io/badge/Scope-directory%20%26%20vpn-lightgrey)

**Prepared by:** Ajay Padmanabhan  
**Submission Date:** 1 January 2027  
**Review Cutoff:** 30 November 2026 (`23:59:59 IST`)

---

## Overview

This repository documents the **Q3 2026–27 Quarterly User Access Review** for **Ghatpath Coach Lines** following the simplified certificate path (`START-HERE.md`). It cross-checks HR leavers (`hr_roster.csv`) and expired contractors (`contractors.csv`) against enabled accounts in `directory` and `vpn`.

> [!CAUTION]
> **Most Urgent Action (Act Today — `F-003`, Critical):**  
> **Aarti Deshpande (`GCL-0181`)** left on `14-11-2026`, yet her `vpn` account remained enabled and recorded a post-exit session (`VS100247`) on `21-11-2026 22:10:12 IST`.  
> **Action:** Escalate to the security lead today as a possible incident, disable all of her accounts immediately, preserve all logs, and **do not contact the former employee**.

---

## Scope & Rules

### In Scope
- **HR Leavers (`AR-1` — `LEAVER_ENABLED`):** Employees with `status = Left` who still have enabled `directory` or `vpn` accounts.
- **Post-Exit Activity (`AR-2` — `POST_EXIT_ACTIVITY`):** Leaver accounts showing login or VPN activity after their exit date.
- **Expired Contractors (`AR-3` — `CONTRACTOR_EXPIRED`):** Contractors with `access_end < 30-11-2026` who still have enabled `directory` or `vpn` accounts.

### Out of Scope (Simplified Path)
- `booking_console` and `finance` Segregation of Duties (SoD) checks.

---

## Summary of Findings

| Finding Type | `directory` | `vpn` | Total |
| :--- | :---: | :---: | :---: |
| `POST_EXIT_ACTIVITY` | 0 | 1 | **1** |
| `LEAVER_ENABLED` | 2 | 3 | **5** |
| `CONTRACTOR_EXPIRED` | 1 | 1 | **2** |
| **Total** | **3** | **5** | **8** |

### Complete Findings Register

| Finding | Person (`person_id`) | Status & Date | System & Account | Severity | Required Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`F-001`** | Aarti Deshpande (`GCL-0181`) | Left `14-11-2026` | `directory` (`aarti.deshpande`) | High | Disable within 1 working day. |
| **`F-002`** | Aarti Deshpande (`GCL-0181`) | Left `14-11-2026` | `vpn` (`aarti.deshpande`) | High | Disable within 1 working day. |
| **`F-003`** | Aarti Deshpande (`GCL-0181`) | Left `14-11-2026` *(VPN `VS100247` on `21-11-2026`)* | `vpn` (`aarti.deshpande`) | **Critical** | **Escalate today**, keep all logs, disable all accounts, do not contact her. |
| **`F-004`** | Harshad Shaikh (`GCL-0182`) | Left `16-10-2026` | `directory` (`harshad.shaikh`) | High | Disable within 1 working day. |
| **`F-005`** | Harshad Shaikh (`GCL-0182`) | Left `16-10-2026` | `vpn` (`harshad.shaikh`) | High | Disable within 1 working day. |
| **`F-006`** | Seema Pujari (`CTR-04`) | Contract ended `31-10-2026` | `directory` (`ext.seema.pujari`) | High | Disable within 1 working day and notify sponsor (`GCL-0154`). |
| **`F-007`** | Kailas Sawant (`CTR-12`) | Contract ended `15-11-2026` | `vpn` (`ext.kailas.sawant`) | High | Disable within 1 working day and notify sponsor (`GCL-0188`). |
| **`F-008`** | Madhuri Gavade (`GCL-0037`) | Left `30-09-2026` | `vpn` (`madhuri.gavade`, `admin`) | High | Disable within 1 working day and audit recent admin activity. |

---

## Artifacts & Links

- **Findings Sheet (`findings.template`):** [Open Google Sheet](https://docs.google.com/spreadsheets/d/1pX4Kt74XFN62AllhUv_Dd9UI1JFLWGXqnjYHIAl9kLA/edit?usp=sharing)
- **Identity Map (`identity_map.template`):** [Open Google Sheet](https://docs.google.com/spreadsheets/d/1s8pxm4RH2nXBBB2Xvau3v13nTRF3JzEVFCJYFcSKxdo/edit?usp=sharing)
- **Access Review Report (`ACCESS-REVIEW-REPORT.md`):** [Open Google Doc](https://docs.google.com/document/d/1lu2YyMKw8sHvcJm8W-swvZWl_-XTqPwdrpxJZC4E3q4/edit?usp=sharing)

### Suggested Repository Layout

```text
.
├── README.md
├── ACCESS-REVIEW-REPORT.md
├── findings.csv
└── identity_map.csv
```

---

## Method & Data Normalization

- **Identity Matching:** Linked the 8 finding accounts to `person_id` using `employee_id` (3), `directory_username` (4), and `email` (1), with `0` unmatched accounts.
- **Boolean/Flag Normalization:** `directory_accounts.csv` uses `TRUE`/`False` while `vpn_accounts.csv` uses `yes` for active flags; both were normalized when checking enabled accounts.
- **Timezone Alignment:** Timestamps mixing UTC and IST were converted to IST and evaluated against the `30 November 2026 23:59:59 IST` cutoff.
- **Schema Standardization:** Standardized rule codes to `LEAVER_ENABLED` and system names to lowercase (`directory`, `vpn`).

---

## Pre-Submission Checklist

- [ ] Fix `GLC -0037` → `GCL-0037` on row 9 (`madhuri.gavade`) of `identity_map.template` and trim stray cell whitespace.
- [ ] Delete the duplicate `Copy of identity_map` tab from `findings.template`.
- [ ] Clean up raw Markdown escapes in Section 2 of the report Google Doc.
- [ ] Confirm all Drive links are set to **Anyone with the link can view** and test in an incognito window.