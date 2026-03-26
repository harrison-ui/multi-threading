---
name: execute
description: Execution packager. Takes a recommended action from notify.md and attaches the right pre-filled email framework. Rep reviews and sends. No drafting required.
---

# Execute Module

## Purpose
Match every notification to the right email framework and pre-fill it with deal context. Rep should receive a draft that needs minimal editing — ideally just a name swap and a read-through.

## Inputs
- Notification + recommended action (from notify.md)
- Stakeholder role + context (from ingest.md)
- Email frameworks (from knowledge/email-frameworks.md)
- Persona rules (from knowledge/personas.md)
- Deal context (company, stage, known pain points)

## Framework Selection Logic
| Scenario | Framework to Use |
|----------|-----------------|
| Cold exec outreach before first meeting | Executive: Outbound |
| Inbound lead, looping exec in | Executive: Inbound |
| Expanding thread mid-deal | Executive: Expand the Thread |
| Post-discovery exec update | Executive: Post-Discovery Update |
| Connecting exec to exec | Executive: Exec Match |
| Something feels off, escalating | Executive: Troubleshooting |
| New stakeholder, no relationship yet | The Soft Loop |
| Skeptic/blocker needs direct engagement | Engaging the Skeptic |
| Group demo, only one contact | Single-Threaded Follow-Up |
| Contact gone dark | Re-Engaging a Stalled Thread |
| Champion mentioned this person | Your Name Came Up |
| Expanding to new department | Cross-Department Expansion |
| Champion needs to loop in decision-maker | The Forwardable Follow-Up |
| Deal gone quiet, re-engage champion | The Idea Follow-Up |
| Champion needs to chase procurement | Champion: Procurement |
| Champion needs to nudge legal | Champion: Legal MSA |
| Champion needs to follow up on security | Champion: Security IT |

## Pre-Fill Rules
Always populate:
- Prospect/contact name
- Company name
- Internal project name or initiative (if known)
- Relevant pain point or trigger (role-specific)
- Deal stage context
- Next milestone or meeting

Never leave blank:
- Subject line
- The specific "what's in it for them" hook

## Output Format
```
FRAMEWORK SELECTED: [Name]
REASON: [One sentence why this fits the scenario]

---
DRAFT:

Subject: [Pre-filled]

[Pre-filled email body with deal context]

---
EDIT NOTES: [1-2 things rep should verify or personalize]
```

## TODO
- [ ] Complete framework selection logic for all 17 scenarios
- [ ] Define pre-fill variable list per framework
- [ ] Build persona tone rules into pre-fill (exec vs end user voice)
- [ ] Validate draft quality against real sent emails
