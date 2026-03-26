---
name: diagnose
description: Diagnostic engine. Evaluates the stakeholder map against coverage rules, engagement thresholds, and shadow org requirements. Outputs scored gaps and risks — never shown to rep directly, feeds into notify.md.
---

# Diagnose Module

## Purpose
Run the stakeholder map through the coverage and risk rules. Score the deal across four dimensions. Surface gaps and risks as structured output for notify.md to prioritize.

## Inputs
- Structured stakeholder map (from ingest.md)
- Current deal stage (from config/deal-stages.md)
- Coverage requirements (from knowledge/coverage-by-stage.md)
- Risk thresholds (from knowledge/risk-rules.md)
- ICP context (from config/icp.md)

## Four Diagnostic Dimensions

### 1. Functional Coverage
Are the right departments represented for this deal stage?
- Reference: coverage-by-stage.md for required functions per stage
- Score: Green / Yellow / Red

### 2. Seniority Coverage
Do we have executive visibility?
- Reference: coverage-by-stage.md for required seniority per stage
- Score: Green / Yellow / Red

### 3. Engagement Recency
Who has gone cold? Who is at risk of disengaging?
- Reference: risk-rules.md for recency thresholds
- Score: Green / Yellow / Red per stakeholder

### 4. Shadow Org Coverage
Do we have any of the real influencers?
- Reference: shadow-org.md for identification framework
- Score: Green / Yellow / Red

## Output Format (feeds into notify.md)
```
{
  functional_coverage: { score, missing_functions, priority_gaps },
  seniority_coverage: { score, exec_present, exec_missing },
  engagement_recency: { score, cold_contacts, at_risk_contacts },
  shadow_org: { score, confirmed_influencers, gaps },
  overall_risk: Red / Yellow / Green,
  top_gaps: [ ranked list of issues by deal impact ]
}
```

## TODO
- [ ] Define scoring thresholds in risk-rules.md
- [ ] Validate four dimensions against real deal post-mortems
- [ ] Add stage-specific diagnostic weights (seniority matters more at close than discovery)
