---
name: ingest
description: Data ingestion module. Collects and structures everything known about a deal's stakeholders. Called on new deal initialization and after every call.
---

# Ingest Module

## Purpose
Take raw deal input from the rep and structure it into a clean stakeholder map. This is the data foundation everything else runs on.

## Inputs
- Company name
- Known contacts (name, title, department, last interaction date)
- Deal stage
- Brief context on last interaction or current status
- Fathom transcript (if available — paste directly)
- Any champion intel on shadow org influencers

## What This Module Does
1. Structures known contacts into stakeholder map format
2. Calls ZoomInfo/Apollo to enrich org chart (formal hierarchy)
3. Flags missing functions/seniority levels
4. Extracts any shadow org signals from transcript or rep notes
5. Identifies engagement recency per stakeholder
6. Outputs clean stakeholder map for diagnose.md to evaluate

## Stakeholder Map Format
| Name | Title | Dept | Seniority | Last Touch | Engagement | Shadow Org Signal |
|------|-------|------|-----------|------------|------------|-------------------|
| | | | | | | |

## Enrichment Logic
- Primary source: ZoomInfo
- Fallback: Apollo
- Shadow org: rep input only (cannot be automated — comes from champion discovery)

## Fathom Transcript Extraction
If transcript provided, extract:
- New names/titles mentioned
- Concerns or objections raised (flag potential blockers)
- References to other stakeholders ("you should talk to...")
- Any signals about internal influence or decision process

## TODO
- [ ] Define ZoomInfo API call structure for org enrichment
- [ ] Define Fathom transcript parsing prompts
- [ ] Validate stakeholder map format against Attio fields
- [ ] Map fields to Salesforce object model for PRD
