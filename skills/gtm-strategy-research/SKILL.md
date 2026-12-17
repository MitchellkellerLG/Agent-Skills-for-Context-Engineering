---
name: gtm-strategy-research
description: Orchestrates 6-stage GTM research process (market research, TAM mapping, ICP validation, account sourcing, keywords, messaging). Use for new client onboarding, vertical expansion, or comprehensive ICP development. Adapts execution based on stage outputs.
---

# GTM Strategy Research System

Orchestrated 6-stage process for go-to-market research and messaging development.

## When to Use This Skill

- New client onboarding requiring full GTM research
- Expanding into new verticals or geographies
- Comprehensive ICP development from scratch
- Building messaging foundation for outbound campaigns
- Creating keyword targeting strategies for lead sourcing

## When NOT to Use This Skill

- Quick ICP lookups (use web search directly)
- Single-company research (use a page scraping/fetch tool, such as any URL reader)
- Campaign refresh with existing messaging (use [skills/cold-email-v2](../cold-email-v2/))
- List enrichment only (use list building workflows)
- Existing GTM strategy needs minor updates

## Quick Reference

| Scenario | Stages to Run | Estimated Searches |
| -------- | ------------- | ------------------ |
| New client onboarding | All 6 stages | 100-150 |
| New vertical expansion | Stages 1-3, 5-6 | 70-110 |
| Campaign refresh | Stages 5-6 only | 10-20 |
| List building focus | Stages 4-5 | 40-70 |

## Execution Flow

```
┌─────────────────────┐
│   Client Context    │
│ (company, industry) │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ Stage 1: Market     │──► Outputs: company analysis, competitive intel
│ Research (30-50)    │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ Stage 2: TAM        │──► Outputs: prioritized segments, NAICS codes
│ Mapping (20-30)     │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ Stage 3: ICP        │──► Outputs: personas, pain points, triggers
│ Validation (20-30)  │
└──────────┬──────────┘
           │
    ┌──────┴──────┐
    ▼             ▼
┌────────┐   ┌────────┐
│Stage 4 │   │Stage 5 │
│Sourcing│   │Keywords│
│(30-50) │   │(10-20) │
└────┬───┘   └────┬───┘
     └──────┬─────┘
            ▼
┌─────────────────────┐
│ Stage 6: Messaging  │──► Invokes [skills/cold-email-v2](../cold-email-v2/)
│ (synthesis)         │
└─────────────────────┘
```

## Adaptation Rules

After each stage, evaluate outputs to adapt subsequent stages:

| After Stage | Evaluate | Adapt Next Stage |
| ----------- | -------- | ---------------- |
| 1 (Market) | Competitor density, market maturity | If crowded: emphasize differentiation in TAM |
| 2 (TAM) | Segment count, priority scores | If <5 viable segments: expand search criteria |
| 3 (ICP) | Persona clarity, pain intensity | If weak pains: add research loops |
| 4 (Sourcing) | Source quality, data availability | If poor sources: adjust keywords |
| 5 (Keywords) | Match rate estimates | If low match: revisit title variations |

## State Persistence

Between stages, persist outputs to: `research/[client]/gtm-research-state.md`

Store:

1. **Accumulated outputs** - All stage outputs as markdown sections
2. **Adaptation notes** - Decisions made based on outputs
3. **Search log** - Queries executed with results summary
4. **Client context** - Original inputs plus discovered insights

## Stage Invocation Pattern

For each stage:

1. Load the relevant stage file from [stages/](stages/)
2. Execute with Web Search or a page scraping/fetch tool (any URL reader)
3. Validate against [references/quality-checklists](references/quality-checklists.md)
4. Store output in state file
5. Check adaptation rules before proceeding

## Files in This Skill

| File | Purpose | Load When |
| ---- | ------- | --------- |
| **SKILL.md** | Orchestration (this file) | Always |
| [stages/01-market-research](stages/01-market-research.md) | Stage 1 prompts | Executing Stage 1 |
| [stages/02-tam-mapping](stages/02-tam-mapping.md) | Stage 2 prompts | Executing Stage 2 |
| [stages/03-icp-validation](stages/03-icp-validation.md) | Stage 3 prompts | Executing Stage 3 |
| [stages/04-account-sourcing](stages/04-account-sourcing.md) | Stage 4 prompts | Executing Stage 4 |
| [stages/05-keywords](stages/05-keywords.md) | Stage 5 prompts | Executing Stage 5 |
| [contracts/io-schemas](contracts/io-schemas.md) | Input/output contracts | Before any stage |
| [references/search-strategy](references/search-strategy.md) | Research methodology | First execution |
| [references/quality-checklists](references/quality-checklists.md) | Validation criteria | After each stage |
| [references/examples](references/examples.md) | Worked examples | Learning/debugging |

## Tool Integration

### Primary: Web Search

Use for market data, trends, news, industry reports.

- Cast wide first, then narrow based on findings
- Minimum search counts per stage (see stage files)
- Save URLs for citation

### Secondary: Page Scraping Tool

Use for deep page scraping when web search summary insufficient.

- Competitor websites (pricing, case studies)
- Industry directories
- Job posting analysis

Use the documentation for your chosen page scraping/fetch tool for tool-specific operations.

### Stage 6: Copywriting

After Stages 1-5 complete, invoke [skills/cold-email-v2](../cold-email-v2/) with:

- Personas from Stage 3
- Pain points and triggers from Stage 3
- Industry terminology from Stages 1-2
- Segment priorities from Stage 2

## Common Mistakes

| Mistake | Fix |
| ------- | --- |
| Skipping Stage 1 | Always start with market research - it informs everything |
| Too few searches | Enforce minimums: 30-50 for Stages 1,4; 20-30 for Stages 2,3 |
| Not feeding outputs forward | Each stage builds on previous - store and reference outputs |
| Generic messaging | Use persona-specific pain points from Stage 3 |
| Missing NAICS codes in Stage 2 | Required for accurate data sourcing in Stage 4 |
| Ignoring adaptation rules | Check outputs, adjust approach before proceeding |

## Related Skills

- [skills/cold-email-v2](../cold-email-v2/) - For Stage 6 copy generation
- list building workflows - For post-research list building
- campaign analysis workflows - For measuring messaging effectiveness

---

**Last Updated:** 2025-12-29
**Version:** 2.0.0
