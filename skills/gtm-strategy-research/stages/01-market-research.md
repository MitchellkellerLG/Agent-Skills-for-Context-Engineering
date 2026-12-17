---
name: gtm-market-research
description: Executes deep market research for GTM strategy. Use when starting new client onboarding or researching unfamiliar markets. Produces company analysis, market landscape, value propositions, and competitive intelligence.
---

# Stage 1: Deep Market Research

**Search Minimum:** 30-50 searches across company site, competitors, industry reports, news

## Input Contract

```yaml
required:
  - client_company_name: string
optional:
  - client_website: string
  - known_competitors: list[string]
  - target_industries: list[string]
  - existing_research: string
  - specific_questions: list[string]
```

## Output Contract

```yaml
produces:
  company_analysis:
    core_offerings: list[string]
    revenue_models: list[string]
    geographic_presence: list[string]
    tech_stack: list[string]
  market_landscape:
    tam_estimate: string
    market_segments: list[string]
    buyer_journey: string
    regulatory_factors: list[string]
  value_propositions:
    primary_value_drivers: list[string]
    quantifiable_roi: list[string]
    competitive_advantages: list[string]
  competitive_intelligence:
    direct_competitors: list[object]
    indirect_competitors: list[string]
    competitive_gaps: list[string]
  gtm_challenges:
    sales_cycle_complexity: string
    buyer_education_needs: string
    economic_sensitivity: string
  search_log:
    total_searches: int
    key_sources: list[string]
```

## Execution Prompt

You are conducting comprehensive market intelligence for **{{client_company_name}}**.

### Research Sequence

**Phase 1: Company Deep-Dive (10-15 searches)**

Use web search to find:

1. Company website content (if no URL provided, find it)
2. LinkedIn company page
3. Crunchbase/PitchBook profile
4. Recent news and press releases
5. Customer reviews (G2, Capterra, Trustpilot)

Search queries to execute:

- `"{{client_company_name}}" company overview`
- `"{{client_company_name}}" products services offerings`
- `"{{client_company_name}}" pricing`
- `"{{client_company_name}}" customers case studies`
- `"{{client_company_name}}" reviews`
- `"{{client_company_name}}" funding valuation`
- `"{{client_company_name}}" competitors`

**Phase 2: Competitive Landscape (10-15 searches)**

For each known competitor (or discover top 5):

- Core offerings comparison
- Pricing model differences
- Market positioning
- Customer reviews and complaints

Search queries:

- `"{{competitor}}" vs alternatives`
- `"{{competitor}}" pricing plans`
- `"{{competitor}}" customer reviews complaints`
- `best {{category}} software/services 2024 2025`

**Phase 3: Market Analysis (10-20 searches)**

- Industry reports and market sizing
- Buyer journey documentation
- Regulatory environment
- Trend analysis

Search queries:

- `{{industry}} market size TAM 2024 2025`
- `{{industry}} buyer journey B2B`
- `{{industry}} regulations compliance requirements`
- `{{industry}} trends challenges 2025`

### Using a Page Scraping Tool

If Web Search provides insufficient detail, use a page scraping/fetch tool (any URL reader) to:

- Scrape competitor pricing pages (full tier details)
- Extract case study specifics from competitor sites
- Pull job descriptions for pain point signals

## Quality Checklist

Before completing Stage 1, verify:

- [ ] 30+ distinct searches conducted
- [ ] Quantifiable market size data captured
- [ ] Minimum 3 direct competitors profiled
- [ ] Minimum 2 indirect competitors/alternatives identified
- [ ] Clear value propositions articulated
- [ ] Specific market challenges documented
- [ ] Industry terminology captured for later stages
- [ ] Sources documented for all major claims

## Adaptation Signals

Flag for Stage 2 adaptation if:

- **Market highly fragmented** (>10 direct competitors) → Emphasize niche positioning
- **Market consolidated** (2-3 dominant players) → Focus on differentiation angles
- **Regulatory complexity high** → Weight compliance-ready segments higher
- **International presence** → Consider geographic segmentation

## Output Format

Structure output as:

```markdown
# Market Research: {{client_company_name}}

Date: {{date}}
Searches Conducted: {{count}}

## Company Analysis

[structured findings]

## Market Landscape

[structured findings with TAM data]

## Value Proposition Analysis

[structured findings with ROI data]

## Competitive Intelligence

[competitor profiles with comparison matrix]

## GTM Challenges Identified

[structured list with severity ratings]

## Key Sources

[list of URLs used]

## Adaptation Notes for Stage 2

[specific guidance based on findings]
```
