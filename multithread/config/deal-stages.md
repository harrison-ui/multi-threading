---
name: deal-stages
description: Search Party's deal stage definitions mapped to multi-threading requirements. Connects Attio stage names to the coverage-by-stage.md framework. Will map to Salesforce stages in future build.
---

# Deal Stages

## Overview
This file maps Search Party's actual CRM stage names to the multi-threading coverage framework. When the system reads a deal stage, it uses this file to know which section of coverage-by-stage.md to apply.

## Current CRM: Attio
**TODO — map Attio stage names to framework stages**

| Attio Stage Name | Framework Stage | Coverage Requirements |
|-----------------|-----------------|----------------------|
| TODO | Discovery | coverage-by-stage.md §Stage 1 |
| TODO | Demo/Evaluation | coverage-by-stage.md §Stage 2 |
| TODO | POC/Technical Eval | coverage-by-stage.md §Stage 3 |
| TODO | Close | coverage-by-stage.md §Stage 4 |

## Future CRM: Salesforce
**TODO — map Salesforce opportunity stage names when migrating**

## Stage Timing Thresholds
How long should a deal be at each stage before escalation?

| Stage | Expected Duration | Escalation Trigger |
|-------|------------------|-------------------|
| Discovery | TODO | TODO |
| Demo/Evaluation | TODO | TODO |
| POC/Technical Eval | TODO | TODO |
| Close | TODO | TODO |

## TODO
- [ ] Pull actual Attio stage names and map them
- [ ] Define timing thresholds from pipeline data
- [ ] Add stage exit criteria (what has to be true to advance)
- [ ] Map to Salesforce stages for PRD
