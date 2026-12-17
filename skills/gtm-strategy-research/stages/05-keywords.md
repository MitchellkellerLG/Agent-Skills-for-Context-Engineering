---
name: gtm-keywords
description: Generates targeting keywords for B2B contact discovery. Use after ICP validation to create tiered keyword sets optimized for lead sourcing platforms (Apollo, Clay, LinkedIn).
---

# Stage 5: Targeting Keywords Generation

**Search Minimum:** 10-20 searches for terminology research and validation

## Input Contract

```yaml
required:
  - personas: list[object]  # From Stage 3
      - title_variations: list[string]
      - department: string
      - primary_pains: list[string]
  - pain_qualified_segments: list[object]
      - segment_name: string
optional:
  - recommended_sources: list[object]  # From Stage 4
  - industry_terminology: list[string]  # From Stage 1
```

## Output Contract

```yaml
produces:
  keyword_sets: list[object]
    - tier: enum[broad, precision, ultra_targeted]
    - keywords: list[string]
    - keyword_count: int
    - estimated_match_rate: string
    - use_case: string
  title_variations: list[string]
  industry_terms: list[string]
  pain_keywords: list[string]
  search_log:
    total_searches: int
```

## Execution Prompt

Generate comprehensive targeting keywords for **{{client_company_name}}** contact discovery.

### Targeting Parameters

From previous stages:

- Primary Industry: {{segments[0]}}
- Sub-Industry Verticals: {{segments[1:5]}}
- Target Roles: {{personas[*].title_variations}}
- Target Seniority: C-level, VP, Director, Manager
- Pain Points: {{personas[*].primary_pains}}

### Research Sequence

**Phase 1: Title Terminology (5-10 searches)**

Search queries:

- `{{job_title}} alternative titles`
- `{{job_title}} LinkedIn variations`
- `{{job_title}} synonyms job descriptions`
- `{{industry}} {{department}} job titles`
- `{{job_title}} startup vs enterprise titles`

**Phase 2: Industry Terminology (5-10 searches)**

Search queries:

- `{{industry}} terminology glossary`
- `{{industry}} market segments names`
- `{{industry}} sub-sectors categories`
- `{{technology_category}} industry terms`

### Keyword Intelligence Framework

**Job Title Variations (25-50 keywords)**

- Standard formal titles
- Alternative phrasing and variations
- Seniority indicators and modifiers
- Startup/SMB title variations
- Industry-specific title variations

**Industry & Vertical Terms (15-25 keywords)**

- Primary industry descriptors
- Sub-sector terminology
- Market segment language
- Niche specialization terms
- Technology category identifiers

**Solutions & Service Keywords (10-15 keywords)**

- Strategic category terminology
- Technology implementation terms
- Platform and benefit qualifiers
- Vendor ecosystem terminology

**Pain Point & Topical Keywords (5-15 keywords)**

- Challenge description language
- Problem state terminology
- Budget approval terminology
- Initiative and project descriptors
- Regulatory/compliance language

**Company & Technology Descriptors (5-15 keywords)**

- Technology stack terminology
- Business model indicators
- Market position indicators
- Org model or scale indicators

**Intent & Behavior Signals (3-5 keywords)**

- Research behavior indicators
- Purchase journey language
- Vendor engagement signals

**Technical Specifications (5-10 keywords)**

- Technical implementation language
- Compatibility and integration terms
- Workflow gap indicators

### Keyword Tier Structure

**Tier 1: Broad Coverage (45-50 keywords)**

Purpose: Maximum reach for initial prospecting
Match Rate: ~15-25% expected
Use Case: Apollo/ZoomInfo bulk searches

**Tier 2: Precision (25-30 keywords)**

Purpose: Higher-intent targeting
Match Rate: ~30-45% expected
Use Case: LinkedIn Sales Navigator, targeted campaigns

**Tier 3: Ultra-Targeted (20-25 keywords)**

Purpose: Premium lead identification
Match Rate: ~50-70% expected
Use Case: ABM campaigns, high-value accounts

## Quality Checklist

Before completing Stage 5, verify:

- [ ] 10+ searches conducted for terminology
- [ ] Three keyword tiers delivered
- [ ] 45-50 keywords in broad tier
- [ ] 25-30 keywords in precision tier
- [ ] 20-25 keywords in ultra-targeted tier
- [ ] No duplicate terms across tiers
- [ ] Title variations from Stage 3 incorporated
- [ ] Industry terms from Stage 1 included
- [ ] Platform compatibility verified (Apollo, Clay, LinkedIn)
- [ ] Match rate estimates provided

## Adaptation Signals

Flag for Stage 6 (messaging) adaptation if:

- **Low match rate estimates** → Messaging should address broader audience
- **Highly technical keywords** → Messaging needs technical credibility
- **Startup-heavy keywords** → Messaging should emphasize agility, speed

## Output Format

```markdown
# Keywords: {{client_company_name}}

Date: {{date}}
Searches Conducted: {{count}}

## Keyword Tiers

### Tier 1: Broad Coverage (45-50 keywords)

**Estimated Match Rate:** 15-25%
**Use Case:** Bulk prospecting

**Job Titles:**
[comma-separated list]

**Industries:**
[comma-separated list]

**Technologies:**
[comma-separated list]

### Tier 2: Precision (25-30 keywords)

**Estimated Match Rate:** 30-45%
**Use Case:** Targeted campaigns

[categorized keyword lists]

### Tier 3: Ultra-Targeted (20-25 keywords)

**Estimated Match Rate:** 50-70%
**Use Case:** ABM, high-value accounts

[categorized keyword lists]

## Copy-Paste Ready Formats

### Apollo Search String

```
[formatted for Apollo import]
```

### LinkedIn Sales Navigator

```
[formatted for LinkedIn]
```

### Clay Columns

```
[formatted for Clay enrichment]
```

## Adaptation Notes for Stage 6

[messaging implications based on keyword patterns]
```
