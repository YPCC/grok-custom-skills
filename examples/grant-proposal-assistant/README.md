# grant-proposal-assistant example

Demonstrates the [grant-proposal-assistant](../../skills/grant-proposal-assistant/) skill on a real NIH sample application.

## Source document

[NIAID Sample Applications](https://www.niaid.nih.gov/grants-contracts/sample-applications) — Karplus R03 (1 R03 AI111416-01):

**Title:** Modeling atomic structure of the EmrE multidrug pump to design inhibitor peptides  
**PI:** Martin Karplus (Harvard)  
**Mechanism:** Parent R03 (PA11-262), 2013

Public educational sample; copyright retained by the awardee; use for nonprofit educational purposes only with credit.

## How the skill was invoked

```
grant-proposal-assistant skill
Please analyze this document in response to R01 grant and help me see the gaps, compliance gaps, and or any audit gaps.
```

(The uploaded PDF was the official NIAID-posted sample.)

## What the skill produced

A structured 8-step review following the skill workflow:

1. **Mechanism identification** — Correctly identified as R03 (6-page Research Strategy) while evaluating against R01 standards as requested.
2. **Core Questions audit** — Flagged missing explicit falsifiable central hypothesis; strong “why now”; good methodological innovation claims; Aim-2 dependency on Aim 1.
3. **Specific Aims review** — Opening hook strong; aims independent language weak; expected-outcome language thin on the Aims page itself.
4. **Significance / Innovation / Approach** — Detailed section-by-section strengths and gaps (pitfalls under-developed, limited lab-generated preliminary data relative to R01 expectations).
5. **Reviewer alignment** — Accessible significance; hypothesis not crystal-clear on page 1; priority claims may be challenged.
6. **Compliance notes** — Structure correct for 2013 R03; gaps relative to modern rigor & reproducibility, resource sharing, etc.

## Key takeaways illustrated

| Issue | Severity for R03 | Severity if rewritten as R01 |
|-------|------------------|------------------------------|
| No explicit testable hypothesis on Aims page | Moderate | High |
| Aim 2 fully depends on Aim 1 models | Tolerated | Common fatal critique |
| Limited laboratory preliminary data | Acceptable for pure computational R03 | Significant weakness |
| Pitfalls & alternatives section thin | Moderate | High |
| Innovation claims of “first” | Acceptable with hedging | Needs careful support |

## How to reuse this example

1. Download any NIAID / NIH sample application PDF.
2. Ask Grok: “Using the grant-proposal-assistant skill, critique this proposal against R01 (or R21 / R03) standards. Focus on core questions, aim independence, and pitfalls.”
3. Iterate: request a revised Specific Aims page or a side-by-side gap table.

## Attribution

Skill adapted from the Claude skill published at  
https://github.com/majiayu000/claude-skill-registry/blob/main/skills/data/grant-proposal-assistant/SKILL.md  
and tailored for the Grok skill format (frontmatter, progressive disclosure, references/).

Sample application posted by NIAID for educational use with the permission of the awardee.
