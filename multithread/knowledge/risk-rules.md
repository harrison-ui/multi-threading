---
name: risk-rules
description: Defines risk thresholds across four dimensions — functional coverage, seniority coverage, engagement recency, and shadow org coverage. Used by diagnose.md to score deal health.
---

# Risk Rules

## Overview
Every deal is scored across four dimensions. Each dimension gets a Red / Yellow / Green score. Overall deal risk is determined by the combination.

## Dimension 1: Functional Coverage
Are the right departments represented for the current deal stage?

| Score | Condition |
|-------|-----------|
| 🟢 Green | All required functions present per coverage-by-stage.md |
| 🟡 Yellow | 1 required function missing |
| 🔴 Red | 2+ required functions missing, or economic buyer unknown past demo stage |

## Dimension 2: Seniority Coverage
Is there executive visibility in the deal?

| Score | Condition |
|-------|-----------|
| 🟢 Green | Executive aware and receiving updates, economic buyer identified |
| 🟡 Yellow | Executive outreach sent but no response (maintain cadence) |
| 🔴 Red | No executive outreach attempted past discovery stage |

## Dimension 3: Engagement Recency
Who has gone cold?

| Score | Condition |
|-------|-----------|
| 🟢 Green | All key stakeholders touched in last 14 days |
| 🟡 Yellow | 1 key stakeholder >14 days since last touch |
| 🔴 Red | Champion >14 days silent, or any stakeholder >30 days silent |

## Dimension 4: Shadow Org Coverage
Do we have real influencers engaged?

| Score | Condition |
|-------|-----------|
| 🟢 Green | At least one confirmed shadow org node engaged |
| 🟡 Yellow | Shadow org questions asked but no clear nodes identified yet |
| 🔴 Red | No shadow org discovery attempted past discovery stage |

## Overall Risk Score
| Overall | Condition |
|---------|-----------|
| 🟢 Green | All four dimensions Green or Yellow |
| 🟡 Yellow | One dimension Red |
| 🔴 Red | Two or more dimensions Red |

## Escalation Rules
- 🔴 Overall Red → surface in next forecast call, immediate intervention required
- 🟡 Overall Yellow → 1-2 notifications generated, action within 48 hours
- 🟢 Overall Green → maintenance mode, standard cadence continues

## TODO
- [ ] Validate recency thresholds against Search Party deal data
- [ ] Add stage-specific risk weighting (seniority more critical at close)
- [ ] Define what "key stakeholder" means vs. peripheral contact
- [ ] Add deal size thresholds (larger deals require tighter coverage)
