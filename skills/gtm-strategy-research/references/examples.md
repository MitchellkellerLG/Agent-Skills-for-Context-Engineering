---
name: gtm-examples
description: Worked examples of GTM strategy research. Reference when learning the workflow or debugging stage outputs.
---

# GTM Strategy Examples

## Example 1: B2B SaaS Company (Full Workflow)

### Client Context

```yaml
client_company_name: "CloudSync Pro"
client_website: "https://cloudsyncpro.io"
known_competitors: ["Zapier", "Make", "Workato"]
target_industries: ["Marketing agencies", "E-commerce"]
```

### Stage 1 Output Summary

```markdown
## Company Analysis

- **Core Offerings:** Workflow automation platform for data sync
- **Revenue Model:** SaaS subscription ($49-499/mo)
- **Geographic Presence:** US, UK, EU
- **Tech Stack:** AWS, Node.js, React

## Market Landscape

- **TAM Estimate:** $12.4B (workflow automation market 2025)
- **Market Segments:** Marketing tech, E-commerce ops, RevOps
- **Competitive Density:** HIGH (>15 direct competitors)

## Competitive Intelligence

| Competitor | Positioning | Price Range | Gap |
| ---------- | ----------- | ----------- | --- |
| Zapier | General purpose | $19-599 | Expensive at scale |
| Make | Technical users | $9-299 | Learning curve |
| Workato | Enterprise | Custom | SMB neglected |

## Adaptation Notes

- High competitive density → Stage 2 should focus on niche segments
- SMB gap identified → Consider <500 employee companies
```

### Stage 2 Output Summary

```markdown
## Prioritized Segments

| Rank | Segment | NAICS | Score | Size | Companies |
| ---- | ------- | ----- | ----- | ---- | --------- |
| 1 | Digital Marketing Agencies | 541810 | 8.5 | $2.1B | 45,000 |
| 2 | E-commerce Operations | 454110 | 8.2 | $3.4B | 82,000 |
| 3 | SaaS RevOps Teams | 541512 | 7.8 | $890M | 12,000 |
| 4 | Real Estate Tech | 531210 | 7.1 | $1.2B | 28,000 |
| 5 | Healthcare Admin | 621111 | 6.8 | $2.8B | 35,000 |

## Adoption Readiness

- Digital Marketing Agencies: mainstream
- E-commerce Operations: early
- SaaS RevOps: early
- Real Estate Tech: laggard
- Healthcare Admin: laggard

## Adaptation Notes

- Top 2 segments are tech-forward → Can lead with advanced features
- Healthcare/Real Estate laggard → Emphasize ease-of-use if targeting
```

### Stage 3 Output Summary

```markdown
## Persona: Marketing Operations Manager

**Title Variations:**
- Marketing Operations Manager
- MOps Manager
- Marketing Technology Manager
- MarTech Manager
- Marketing Systems Manager

**Primary Pains:**

| Pain | Type | Impact | Trigger |
| ---- | ---- | ------ | ------- |
| Manual data entry between tools | Time | 10+ hrs/week | New tool adoption |
| Campaign attribution broken | Business | 15% budget waste | Quarterly reviews |
| Lead sync delays | Revenue | $50K+ lost MQLs/mo | Sales complaints |

**Buying Behavior:**
- Researches: G2, peer communities, vendor webinars
- Decision criteria: Ease of setup, price, integrations count
- Budget authority: Up to $500/mo without approval
- Objections: "We tried automation before and it broke"

**Message Angle:** Reliability and set-it-forget-it automation
```

### Stage 4 Output Summary

```markdown
## Source Tiers

### Primary (Immediate Use)

1. **Apollo.io** - Quality: 8/10, Cost: $$$, Volume: 40K+ MOps
2. **LinkedIn Sales Navigator** - Quality: 9/10, Cost: $$, Volume: 25K+
3. **G2 Buyer Intent** - Quality: 7/10, Cost: $$$$, Volume: 5K high-intent

### Secondary (Pipeline Growth)

4. **MarTech Stack directories** - Quality: 6/10, Cost: Free, Volume: 15K
5. **Agency directories (Clutch, UpCity)** - Quality: 7/10, Cost: Free, Volume: 20K

### Experimental

6. **Job postings (Indeed/LinkedIn)** - Scrape for "marketing automation" hires
7. **Conference attendee lists** - MOps conferences
```

### Stage 5 Output Summary

```markdown
## Tier 1: Broad (48 keywords)

**Titles:**
Marketing Operations Manager, MOps Manager, Marketing Technology Manager,
MarTech Manager, Marketing Systems Manager, Marketing Automation Manager,
Demand Gen Manager, Growth Marketing Manager, Digital Marketing Manager...

**Industries:**
Digital marketing agency, Performance marketing, Media buying,
Creative agency, Full-service agency, Boutique agency...

## Tier 2: Precision (28 keywords)

Marketing Operations Manager at agency, MOps Director digital marketing,
VP Marketing Operations 50-500 employees, Head of MarTech...

## Tier 3: Ultra-Targeted (22 keywords)

Marketing Operations Manager Zapier user, MOps Manager HubSpot Salesforce,
MarTech Manager integration challenges, Marketing automation specialist hiring...
```

### Stage 6: Invoke cold-email-v2

Inputs to copywriting skill:

```yaml
personas:
  - Marketing Operations Manager (MOps)
  - Digital Marketing Director
  - Agency Operations Lead
pain_points:
  - Manual data entry (10+ hrs/week)
  - Campaign attribution broken
  - Lead sync delays ($50K+ lost)
triggers:
  - New tool adoption
  - Quarterly reviews
  - Sales team complaints
industry_context:
  - High tech adoption
  - Budget-conscious SMB
  - Time-sensitive campaigns
```

---

## Example 2: Partial Research (Stages 1-3 Only)

### Use Case

Client has existing list sources, needs ICP validation only.

### Abbreviated Flow

```
Stage 1 → Stage 2 → Stage 3 → [Stop]
                              ↓
                     Deliver: Personas + Pain Points
                     for client's existing campaigns
```

### State File

```markdown
# GTM Research State: ExampleClient

## Research Scope
Stages: 1-3 only (ICP validation focus)
Reason: Client has Apollo subscription, needs targeting refinement

## Stage 1: Market Research
**Status:** Complete
**Searches:** 35

[abbreviated output]

## Stage 2: TAM Mapping
**Status:** Complete
**Searches:** 22

[abbreviated output]

## Stage 3: ICP Validation
**Status:** Complete
**Searches:** 28

[full persona output - this is the deliverable]

## Stages 4-6
**Status:** Skipped
**Reason:** Client owns data sourcing, has existing copy
```

---

## Example 3: New Vertical Expansion

### Use Case

Existing client wants to expand from agencies to e-commerce.

### Modified Flow

```
Stage 1 (E-commerce focus only)
    ↓
Stage 2 (E-commerce segments)
    ↓
Stage 3 (E-commerce personas)
    ↓
Stage 5 (E-commerce keywords)
    ↓
Stage 6 (New messaging for e-commerce)
```

### Adaptation Notes

- Skip Stage 4 if using same data sources
- Stage 1 can reference existing company knowledge
- Stage 6 should compare/contrast with agency messaging

---

## Common Patterns

### High-Quality Research Indicators

1. **Search diversity** - Mix of company, competitor, market, persona queries
2. **Source triangulation** - Claims verified across 2-3 sources
3. **Quantified pains** - Dollar amounts, time costs, percentages
4. **Specific triggers** - Not just "when they're ready" but actual events
5. **Objection preparedness** - Real concerns, not generic "budget/timing"

### Red Flags in Research

1. **Generic pains** - "They want to save time" (too vague)
2. **Missing competitors** - Market appears empty (under-researched)
3. **No NAICS codes** - Stage 4 sourcing will struggle
4. **Single-source TAM** - Market size not validated
5. **Persona assumptions** - No job posting or LinkedIn validation
