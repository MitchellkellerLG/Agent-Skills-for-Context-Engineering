---
name: gtm-tam-mapping
description: Creates comprehensive TAM map with prioritized industry segments. Use after market research to identify and rank target segments with NAICS codes and sizing data.
---

# Stage 2: TAM Mapping

**Search Minimum:** 20-30 searches for industry data, NAICS codes, segment sizing

## Input Contract

```yaml
required:
  - market_segments: list[string]  # From Stage 1
  - tam_estimate: string           # From Stage 1
  - competitive_density: enum[low, medium, high]
  - industry_terminology: list[string]
optional:
  - regulatory_factors: list[string]
  - buyer_journey_notes: string
```

## Output Contract

```yaml
produces:
  prioritized_segments: list[object]
    - segment_name: string
    - naics_code: string
    - priority_score: int (1-10)
    - market_size: string
    - company_count: int
    - avg_deal_size: string
    - sales_cycle: string
  adoption_readiness: dict[segment_name, enum[early, mainstream, laggard]]
  segment_specific_pains: dict[segment_name, list[string]]
  search_log:
    total_searches: int
    key_sources: list[string]
```

## Execution Prompt

Create a comprehensive TAM map for **{{client_company_name}}** using the market research from Stage 1.

### Research Sequence

**Phase 1: Industry Segmentation (10-15 searches)**

Map every viable industry and sub-industry segment that qualifies as a potential customer.

Search queries:

- `{{industry}} NAICS codes list`
- `{{industry}} market segments breakdown`
- `{{industry}} sub-industries verticals`
- `{{segment}} market size 2024 2025`
- `{{segment}} number of companies US`

**Phase 2: Segment Analysis (10-15 searches)**

For each identified segment, research:

- Primary business challenges creating urgency
- Budget context and buying likelihood
- Regulatory/compliance requirements
- Success metrics they measure
- Industry-specific standards

Search queries:

- `{{segment}} biggest challenges 2025`
- `{{segment}} software budget trends`
- `{{segment}} compliance requirements`
- `{{segment}} KPIs metrics`

### Segment-Specific Analysis

For each identified industry segment, detail:

| Factor | Research Question |
| ------ | ----------------- |
| Primary Challenge | What core problems create buying urgency? |
| Budget Context | When do they typically buy vs. freeze spending? |
| Regulatory Context | What industry-specific constraints exist? |
| Success Metrics | How do they measure solution effectiveness? |
| Competitive Landscape | What incumbent solutions exist? |

### Prioritization Framework

Rank segments using these criteria (0-10 scores):

| Criterion | Weight | Description |
| --------- | ------ | ----------- |
| Market Size | 25% | Revenue potential and company count |
| Sales Cycle | 25% | Efficiency of closing deals |
| Solution Fit | 25% | How well client solves their problem |
| Competition | 25% | Intensity of existing solutions |

**Priority Score Formula:** `(Size*0.25 + Cycle*0.25 + Fit*0.25 + (10-Competition)*0.25)`

## Quality Checklist

Before completing Stage 2, verify:

- [ ] 20+ searches conducted for industry data
- [ ] Minimum 15 industry segments identified
- [ ] NAICS codes provided for all segments
- [ ] Market sizing data for top 10 segments
- [ ] Prioritization scores (1-10) assigned to all
- [ ] Segment definitions are mutually exclusive
- [ ] Adoption readiness classified for each
- [ ] Budget authority ranges estimated

## Adaptation Signals

Flag for Stage 3 adaptation if:

- **<5 viable segments** → Expand search criteria, consider adjacent markets
- **All segments score <5** → Re-evaluate client's market fit
- **High regulatory segments dominate** → Emphasize compliance messaging in Stage 3
- **Long sales cycles prevalent** → Focus on relationship-building personas

## Output Format

```markdown
# TAM Mapping: {{client_company_name}}

Date: {{date}}
Searches Conducted: {{count}}

## Segment Prioritization Matrix

| Rank | Segment | NAICS | Score | Market Size | Companies | Avg Deal |
| ---- | ------- | ----- | ----- | ----------- | --------- | -------- |
| 1 | ... | ... | ... | ... | ... | ... |

## Top 10 Segments: Deep Analysis

### 1. [Segment Name]

- **NAICS Code:**
- **Priority Score:** X/10
- **Market Size:**
- **Company Count:**
- **Adoption Readiness:** early | mainstream | laggard
- **Primary Challenges:**
- **Budget Context:**
- **Regulatory Factors:**

[Repeat for top 10]

## Segment-Specific Pain Points

[Dict mapping segment to pains]

## Key Sources

[list of URLs used]

## Adaptation Notes for Stage 3

[specific guidance for persona development]
```
