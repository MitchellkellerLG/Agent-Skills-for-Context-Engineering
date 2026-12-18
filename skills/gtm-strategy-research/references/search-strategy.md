---
name: gtm-search-strategy
description: Research methodology for GTM strategy stages. Use when executing web searches to ensure comprehensive coverage.
---

# Search Strategy Guide

## Web Search Best Practices

### Query Construction Patterns

**Pattern 1: Company-Specific**

```
"{{company_name}}" + keyword
"{{company_name}}" site:linkedin.com
"{{company_name}}" reviews OR complaints
```

**Pattern 2: Market/Industry**

```
{{industry}} market size TAM 2024 2025
{{industry}} trends challenges report
{{industry}} buyer journey B2B enterprise
```

**Pattern 3: Competitor Discovery**

```
"{{company}}" vs alternatives
best {{category}} software 2024 2025
{{category}} comparison matrix
```

**Pattern 4: Persona Research**

```
"{{job_title}}" responsibilities challenges
"{{job_title}}" day in the life
"{{job_title}}" job description {{industry}}
```

**Pattern 5: Pain Point Validation**

```
{{industry}} {{problem}} statistics
cost of {{problem}} for businesses
{{job_title}} biggest frustrations 2025
```

### Search Sequencing

1. **Broad first** - Understand the landscape
2. **Narrow second** - Deep dive on promising areas
3. **Verify third** - Cross-reference claims with multiple sources
4. **Fill gaps last** - Target missing information specifically

### Source Quality Hierarchy

| Tier | Source Type | Trust Level | Examples |
| ---- | ----------- | ----------- | -------- |
| 1 | Industry reports | High | Gartner, Forrester, IBISWorld |
| 2 | Company official | High | Website, press releases |
| 3 | Professional platforms | Medium-High | LinkedIn, G2, Capterra |
| 4 | News outlets | Medium | TechCrunch, industry pubs |
| 5 | Aggregators | Medium | Crunchbase, PitchBook |
| 6 | General web | Low-Medium | Blogs, forums |

### When to Use a Page Scraping Tool

Use a page scraping/fetch tool (any URL reader) for deep scraping when:

- web search summary is too shallow
- Need full pricing tier details
- Case study specifics required
- Job description analysis needed
- Competitor page structure analysis

**Example scraping prompt:**

```
Fetch and extract from {{url}}
- Fields: {{specific_fields_needed}}
- Format: structured JSON or markdown
```

## Search Minimums by Stage

| Stage | Minimum | Focus Areas |
| ----- | ------- | ----------- |
| 1: Market Research | 30-50 | Company (15), Competitors (15), Market (20) |
| 2: TAM Mapping | 20-30 | Industry data (10), NAICS (5), Sizing (15) |
| 3: ICP Validation | 20-30 | Personas (15), Pain validation (15) |
| 4: Account Sourcing | 30-50 | Databases (15), Directories (15), Scrapable (20) |
| 5: Keywords | 10-20 | Title variations (10), Industry terms (10) |
| 6: Messaging | 0 | Synthesis only (uses prior outputs) |

**Total: 120-180 searches for complete GTM research**

## Documenting Searches

Log each search with:

```markdown
| # | Query | Source | Key Finding | Used In |
| - | ----- | ------ | ----------- | ------- |
| 1 | "Acme Corp" market size | IBISWorld | $2.4B TAM | Stage 1 |
| 2 | ... | ... | ... | ... |
```

This enables:

- Audit trail for claims
- Identifying research gaps
- Reuse in future research
- Client transparency

## Common Search Mistakes

| Mistake | Fix |
| ------- | --- |
| Too narrow initial queries | Start broad, then narrow |
| Ignoring negative signals | Search for "problems with" and "complaints" |
| Single-source reliance | Cross-reference 2-3 sources minimum |
| Missing competitor research | Always include "vs alternatives" queries |
| Not capturing terminology | Save industry jargon for keyword stage |
| Forgetting to document | Log as you go, not after |

## Query Templates by Use Case

### Company Research

```
"{{company}}" overview
"{{company}}" products services
"{{company}}" pricing plans
"{{company}}" case studies customers
"{{company}}" reviews G2 Capterra
"{{company}}" funding valuation crunchbase
"{{company}}" competitors alternatives
```

### Market Sizing

```
{{industry}} market size 2024 2025
{{industry}} TAM SAM SOM
{{industry}} growth rate forecast
{{industry}} number of companies US
{{industry}} NAICS code
```

### Persona Discovery

```
who buys {{solution}} in {{industry}}
{{industry}} buying committee decision makers
{{job_title}} responsibilities challenges
{{job_title}} reports to org structure
{{job_title}} KPIs success metrics
```

### Pain Validation

```
{{industry}} biggest challenges 2025
{{problem}} cost impact businesses
{{job_title}} frustrations pain points
{{industry}} regulatory compliance requirements
{{problem}} statistics data
```

### Source Discovery

```
{{industry}} company database providers
{{industry}} business directory list
{{industry}} trade associations
{{industry}} conferences events 2025
{{industry}} job postings aggregator
```
