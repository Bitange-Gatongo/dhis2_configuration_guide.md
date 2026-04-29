# DHIS2 Configuration Guide — MMI Kenya Program

## Overview

Complete configuration guide for the MMI Kenya program DHIS2 instance.
Documents all metadata objects — categories, data elements, indicators,
dataset, and dashboard — with rationale for each design decision.

DHIS2 version: 2.42.4
Configuration date: 2024

---

## Design Principle — Top-Down Configuration

This configuration was designed top-down from the program results framework:

```
Step 1: Define indicators needed       (from log frame)
Step 2: Identify data elements needed  (from indicator formulas)
Step 3: Define disaggregations needed  (from PEPFAR MER requirements)
Step 4: Build categories               (disaggregation building blocks)
Step 5: Build category combinations    (disaggregation groupings)
Step 6: Build data elements            (using category combinations)
Step 7: Build indicators               (using data element UIDs)
Step 8: Build dataset                  (bundling data elements)
Step 9: Build dashboard                (using indicators)
```

This sequence prevents the most common DHIS2 configuration failure:
discovering at Step 7 that data elements cannot produce the required
indicators because disaggregations were not designed correctly in Step 3.

---

## Categories

### Sex
| Option | Code |
|---|---|
| Male | MALE |
| Female | FEMALE |

### Age Band (PEPFAR MER Standard)
| Option | Code |
|---|---|
| <1 | AGE_LT1 |
| 1–4 | AGE_1_4 |
| 5–9 | AGE_5_9 |
| 10–14 | AGE_10_14 |
| 15–19 | AGE_15_19 |
| 20–24 | AGE_20_24 |
| 25–29 | AGE_25_29 |
| 30–34 | AGE_30_34 |
| 35–39 | AGE_35_39 |
| 40–44 | AGE_40_44 |
| 45–49 | AGE_45_49 |
| 50+ | AGE_50_PLUS |

Age bands follow PEPFAR MER standard exactly — enabling direct
alignment with DATIM reporting requirements.

### Key Population Type
| Option | Code |
|---|---|
| Female Sex Worker | KP_FSW |
| MSM | KP_MSM |
| PWID | KP_PWID |
| Prisoner | KP_PRISONER |
| Not KP | KP_NONE |

### HTS Result
| Option | Code |
|---|---|
| Positive | RESULT_POS |
| Negative | RESULT_NEG |
| Inconclusive | RESULT_INCONCLUSIVE |
| Declined | RESULT_DECLINED |

---

## Category Combinations

| Name | Categories | Used for |
|---|---|---|
| Sex / Age Band (PEPFAR MER) | Sex + Age Band | ART, PMTCT indicators |
| Sex / Age Band / KP Type | Sex + Age Band + KP Type | Full PEPFAR MER disaggregation |
| HTS Result / Sex / Age Band | HTS Result + Sex + Age Band | HTS testing data |
| No disaggregation | None | Program-level aggregate counts |

---

## Data Elements

All data elements follow naming convention:
`[PROGRAM]_[CODE] — [Full Description]`

All codes follow convention: `MMI_[INDICATOR_CODE]`

### HTS Data Elements

| Name | Code | UID | Category Combination |
|---|---|---|---|
| HTS_TST — HIV Tests Conducted | MMI_HTS_TST | gO3tOVZtpEI | HTS Result / Sex / Age Band |
| HTS_TST_POS — HIV Positive Results | MMI_HTS_TST_POS | FQIj3JOX1cI | Sex / Age Band |
| HTS_REFERRAL — Positives Given Referral Slip | MMI_HTS_REFERRAL | x9DzjLuTyu4 | Sex / Age Band |
| HTS_LINKED_30 — Linked to ART Within 30 Days | MMI_HTS_LINKED_30 | hZcwRnu7ku2 | Sex / Age Band |

### PMTCT and Mentor Mother Data Elements

| Name | Code | UID | Category Combination |
|---|---|---|---|
| PMTCT_ENROLLED — HIV Positive Women Enrolled | MMI_PMTCT_ENROLLED | RMqGhYTLXVL | No disaggregation |
| PMTCT_CASCADE_COMPLETE — Full Cascade Completion | MMI_PMTCT_CASCADE | phVd4q7K3Xz | No disaggregation |
| PMTCT_DELIVERY — Documented Delivery Outcomes | MMI_PMTCT_DELIVERY | mPZ7NUamjXZ | No disaggregation |
| MM_CONTACTS — Mentor Mother Client Contacts | MMI_MM_CONTACTS | ynEtXyAFCXX | No disaggregation |
| MM_CONTACTS_QUALITY — Contacts Meeting Quality Standard | MMI_MM_QUALITY | JdR3pkqAqV1 | No disaggregation |
| EID_DONE — Infants Receiving EID Test | MMI_EID_DONE | Mb3XMpfUGJF | No disaggregation |
| EID_ELIGIBLE — Infants Eligible for EID | MMI_EID_ELIGIBLE | DxKptsgY86P | No disaggregation |

### ART Data Elements

| Name | Code | UID | Category Combination |
|---|---|---|---|
| TX_CURR — Patients Currently on ART | MMI_TX_CURR | TJwi9i0aP5E | Sex / Age Band |
| TX_NEW — New ART Initiations | MMI_TX_NEW | hP7DL9RNDua | Sex / Age Band |
| TX_PVLS_NUM — Patients Virally Suppressed | MMI_TX_PVLS_NUM | MG4QDv063Y9 | Sex / Age Band |
| TX_PVLS_DEN — Patients with VL Result | MMI_TX_PVLS_DEN | MdKcOv0auo5 | Sex / Age Band |
| TX_RET_NUM — Retained on ART 12 Months | MMI_TX_RET_NUM | sohxWciBBH7 | Sex / Age Band |
| TX_RET_DEN — ART Cohort 12 Months | MMI_TX_RET_DEN | yVBVr5V09kh | Sex / Age Band |

### RDQA Data Elements

| Name | Code | UID | Category Combination |
|---|---|---|---|
| RDQA_SOURCE_COUNT — Source Document Count | MMI_RDQA_SOURCE | PkIARHnsJq5 | No disaggregation |
| RDQA_REPORTED_COUNT — Reported Count | MMI_RDQA_REPORTED | VzyrFWUyIaz | No disaggregation |

---

## Indicators

All indicators use Percentage type (factor: 100) unless noted.

| Indicator | Numerator | Denominator | Type |
|---|---|---|---|
| HIV Positivity Rate | HTS_TST_POS | HTS_TST | Percentage |
| HTS Referral Completion Rate | HTS_REFERRAL | HTS_TST_POS | Percentage |
| 30-Day Linkage Rate | HTS_LINKED_30 | HTS_TST_POS | Percentage |
| EMTCT Cascade Completion Rate | PMTCT_CASCADE | PMTCT_DELIVERY | Percentage |
| EID Coverage | EID_DONE | EID_ELIGIBLE | Percentage |
| Viral Suppression Rate (TX_PVLS) | TX_PVLS_NUM | TX_PVLS_DEN | Percentage |
| ART 12-Month Retention Rate | TX_RET_NUM | TX_RET_DEN | Percentage |
| RDQA Verification Ratio | RDQA_SOURCE | RDQA_REPORTED | Rate per 1 |
| Mentor Mother Contact Rate | MM_CONTACTS | PMTCT_ENROLLED | Rate per 1 |

---

## Results Framework Mapping

Every data element traces to a log frame indicator:

| Data Element | Log Frame Level | Indicator | Donor Reporting |
|---|---|---|---|
| HTS_TST | Output 1 | HTS testing volume | DATIM quarterly |
| HTS_TST_POS | Output 1 | HIV positivity rate | DATIM quarterly |
| HTS_REFERRAL | Output 1 | Referral completion rate | Internal monthly |
| HTS_LINKED_30 | Output 1 | 30-day linkage rate | Donor quarterly |
| PMTCT_CASCADE | Purpose | EMTCT cascade completion | Donor quarterly |
| TX_PVLS_NUM/DEN | Purpose | Viral suppression rate | DATIM quarterly |
| TX_CURR | Purpose | ART retention | DATIM quarterly |
| RDQA_SOURCE/REPORTED | Quality | Data quality verification | Internal quarterly |

---

## Dataset

**Name:** MMI Kenya Monthly Program Report
**Code:** MMI_MONTHLY
**Period type:** Monthly
**Timely submission deadline:** 15 days after period end
**Form type:** Section

### Sections

| Section | Data elements |
|---|---|
| HIV Testing Services (HTS) | HTS_TST, HTS_TST_POS, HTS_REFERRAL, HTS_LINKED_30 |
| PMTCT and Mentor Mothers | PMTCT_ENROLLED, PMTCT_CASCADE, PMTCT_DELIVERY, MM_CONTACTS, MM_QUALITY, EID_DONE, EID_ELIGIBLE |
| ART and Viral Load | TX_CURR, TX_NEW, TX_PVLS_NUM, TX_PVLS_DEN, TX_RET_NUM, TX_RET_DEN |
| Data Quality (RDQA) | RDQA_SOURCE_COUNT, RDQA_REPORTED_COUNT |

---

## Dashboard

**Name:** MMI Kenya Program Performance Dashboard

| Visualization | Type | Data | Period |
|---|---|---|---|
| HTS Testing Volume Trend | Line chart | HTS_TST | Last 12 months |
| HIV Testing Cascade | Bar chart | HTS_TST → HTS_TST_POS → HTS_REFERRAL → HTS_LINKED_30 | This quarter |
| Positivity Rate by Facility | Horizontal bar | HIV Positivity Rate | Last 3 months |
| EMTCT Cascade Trend vs Target | Line + target line | EMTCT Cascade Rate | Last 12 months |
| Viral Suppression Rate | Gauge | Viral Suppression Rate | This quarter |
| TX_CURR Age-Sex Distribution | Stacked bar | TX_CURR | This quarter |
| MM Contact Volume and Quality | Combined bar/line | MM_CONTACTS + MM_QUALITY | Last 6 months |
| RDQA Verification Ratio | Bar + reference lines | RDQA Ratio | Last 4 quarters |

---

## User Roles

| Role | Permissions |
|---|---|
| MMI Data Entry | Enter data, view own org unit only, cannot edit metadata |
| MMI Analytics | View data and analytics, cannot enter data or edit metadata |

---

## Configuration Best Practices Applied

1. **Naming convention** — All objects follow `[PROGRAM]_[CODE] — [Description]`
2. **Codes on all objects** — Enables stable API references independent of UIDs
3. **Zero value storage** — Enabled for HTS_TST and TX_CURR
4. **Data element groups** — HTS, PMTCT, ART groups for analytics filtering
5. **In-system documentation** — Description field populated for all data elements
6. **User role separation** — Data entry and analytics roles separate
7. **Results framework mapping** — Every data element traced to log frame indicator
