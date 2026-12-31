## Q3 2026-27 User Access Review — Ghatpath Coach Lines (fictional)

Prepared by: Ajay Padmanabhan Date: 1 January 2027 Review date: 30 November 2026

## 1\. Summary 

Reviewed HR leavers (`hr_roster.csv`), expired contractors (`contractors.csv`), and account exports across `directory` and `vpn`. Raised **8 findings** (**1 Critical**, **7 High**): 5 `LEAVER_ENABLED`, 1 `POST_EXIT_ACTIVITY`, and 2 `CONTRACTOR_EXPIRED`. **Security lead must do today:** escalate Aarti Deshpande’s post-exit VPN activity (`VS100247`) as a possible incident, preserve all logs, disable all of her accounts, and do not contact her. 

## 2\. Findings by type and system

| finding\_type | directory | booking\_console | finance | vpn | booking\_console+finance | Total |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| POST\_EXIT\_ACTIVITY | 0 | 0 | 0 | 1 | 0 | 1 |
| LEAVER\_ENABLED  | 2 | 0 | 0 | 3 | 0 | 5 |
| CONTRACTOR\_EXPIRED  | 1 | 0 | 0 | 1 | 0 | 2 |
| **Total** | 3 | 0 | 0 | 5 | 0 | 8 |

## 3\. Top three risks

**Post-exit VPN access by a leaver (`F-003`, Critical):** Aarti Deshpande (`GCL-0181`) had VPN session `VS100247` after her `14-11-2026` exit while her accounts remained active. For a coach operator, unauthorized VPN access risks ticket/booking tampering or supplier payment fraud. **Fix:** Escalate today, lock logs, disable all accounts, and avoid tipping off the former employee.  
**Privileged leaver VPN account (`F-008`, High):** Madhuri Gavade (`GCL-0037`, IT Support Engineer) left on `30-09-2026` with her `admin` VPN account still enabled. **Fix:** Disable within 1 working day and audit recent admin actions.  
**Unrevoked leaver & expired contractor accounts (`F-001`, `F-002`, `F-004`–`F-007`, High):** Two leavers (`GCL-0181`, `GCL-0182`) and two expired contractors (`CTR-04`, `CTR-12`) still have enabled accounts, creating orphan access into ticketing and vendor workflows. **Fix:** Disable within 1 working day and notify contractor sponsors (`GCL-0154`, `GCL-0188`).

## 4\. Problems in the role matrix itself

Because this simplified check focused on directory and vpn leaver/expiry rules rather than booking\_console and finance SoD rules, no role-matrix SoD violations were tested in scope.

Suggested change: Keep contractor/leaver offboarding tied directly to directory and vpn revocation so privileged/vendor groups (admin, vendor) are automatically disabled on exit\_date or access\_end.

## 5\. Problems in the data

**Mixed boolean/status representations:** `directory_accounts.csv` uses `TRUE`/`False`, while `vpn_accounts.csv` uses `yes`. *Action:* Normalize to a single boolean/status check before comparing.  
**Date & timezone inconsistencies:** HR/contractor dates are IST calendar dates, whereas export timestamps mix UTC and IST (`dd/mm/yyyy` in `booking_console_users.csv`). *Action:* Convert all event timestamps to IST and enforce the `23:59:59 IST` cutoff.  
**Naming/template drift:** `findings.template` had `VPN_ENABLED`, mixed `system` casing, and a stray comma in `F-003`. *Action:* Standardize to `LEAVER_ENABLED`, lowercase system names, and clean evidence strings.

## 6\. Method

Matching: Linked finding accounts to person\_id in the identity\_map tab using employee\_id (3), directory\_username (4), and email (1); 0 unmatched among the 8 finding accounts.

Tools & repeatability: Google Sheets filtering/lookups and CSV/Python checks against the 30 November 2026 cutoff (status \= Left, access\_end \< review\_date). Re-run by exporting fresh directory and vpn snapshots at 09:00 IST, updating identity\_map, and re-checking enabled accounts and post-exit sessions**.**

## 7\. Limits

Could not verify MFA/SSO token revocation, firewall/session logs beyond the exports, or actual bank/payment approvals (`finance_users.csv` checks).  
**Next time:** Request raw VPN auth/audit logs, service-account ownership sign-offs, and offboarding ticket timestamps.