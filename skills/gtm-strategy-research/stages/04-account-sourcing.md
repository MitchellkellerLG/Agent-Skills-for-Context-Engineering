---
name: gtm-account-sourcing
description: Identifies optimal data sources for B2B prospecting. Use after ICP validation to find databases, directories, and scrapable sources for lead list building.
---

# Stage 4: Company Account Sourcing

**Search Minimum:** 30-50 searches for source discovery, evaluation, and extraction planning

## Input Contract

```yaml
required:
  - personas: list[object]  # From Stage 3
      - title_variations: list[string]
      - department: string
  - pain_qualified_segments: list[object]
      - segment_name: string
      - common_pain: string
optional:
  - prioritized_segments: list[object]  # From Stage 2
```

## Output Contract

```yaml
produces:
  recommended_sources: list[object]
    - source_name: string
    - source_type: enum[database, directory, association, scrapable]
    - data_quality_score: int (1-10)
    - cost_tier: enum[free, low, medium, high]
    - estimated_volume: int
    - available_fields: list[string]
    - extraction_difficulty: enum[easy, medium, hard]
    - compliance_notes: string
  source_tiers:
    primary: list[string]      # For immediate use
    secondary: list[string]    # For pipeline growth
    experimental: list[string] # High-potential unproven
  implementation_roadmap: list[object]
    - step: int
    - action: string
    - source: string
    - expected_output: string
  search_log:
    total_searches: int
    key_sources: list[string]
```

## Execution Prompt

Identify optimal data sources for systematic B2B prospecting for **{{client_company_name}}**.

### Target Specifications

From Stage 3 inputs:

- Primary Industry: {{prioritized_segments[0]}}
- Target Titles: {{personas[*].title_variations}}
- Company Size Range: [to be defined]
- Geography: [to be defined]

### Research Sequence

**Phase 1: Industry Databases (10-15 searches)**

Search queries:

- `{{industry}} company database list`
- `{{industry}} B2B data providers`
- `best data sources for {{industry}} leads`
- `{{industry}} business directory`
- `Apollo ZoomInfo alternatives for {{industry}}`

**Phase 2: Association and Industry Lists (10-15 searches)**

Search queries:

- `{{industry}} trade associations list`
- `{{industry}} professional organizations`
- `{{industry}} conferences events 2025`
- `{{industry}} awards recognition programs`
- `{{industry}} certification bodies`

**Phase 3: Scrapable and Signal Sources (10-20 searches)**

Search queries:

- `{{industry}} job postings aggregator`
- `{{industry}} company news monitoring`
- `{{industry}} funding announcements`
- `{{industry}} government contracts database`
- `{{industry}} review sites directories`

### Source Evaluation Criteria

For each discovered source, evaluate:

| Criterion | Score (1-10) | Description |
| --------- | ------------ | ----------- |
| Data Coverage | | % of target market covered |
| Data Quality | | Accuracy and completeness |
| Recency | | Data freshness and update frequency |
| Cost Efficiency | | Cost per qualified contact |
| Accessibility | | Ease/technical barrier to extract |
| Integration | | CRM compatibility and export options |
| Compliance | | GDPR/CAN-SPAM considerations |

### Source Categories to Explore

**Premium Databases (5+ sources)**

- Apollo, ZoomInfo, Cognism, Lusha, RocketReach
- Industry-specific alternatives
- Evaluate: coverage, accuracy, cost

**Industry Directories (5+ sources)**

- Trade association member lists
- Certification body directories
- Industry-specific business directories

**Association and Event Lists (3+ sources)**

- Conference attendee/speaker lists
- Award nomination lists
- Professional group memberships

**Scrapable Sources (5+ sources)**

- Job posting sites (for hiring signals)
- Company review platforms
- News aggregators
- Government databases

**Signal Sources (3+ sources)**

- Funding announcement trackers
- Technology adoption signals
- Company lifecycle indicators

## Quality Checklist

Before completing Stage 4, verify:

- [ ] 30+ searches conducted for source discovery
- [ ] Minimum 15 qualified sources identified
- [ ] Premium databases (5+) evaluated with scores
- [ ] Industry directories (5+) identified
- [ ] Scrapable sources (5+) documented
- [ ] Data quality scores (1-10) for each source
- [ ] Cost per contact estimated where possible
- [ ] Extraction difficulty rated
- [ ] Compliance factors noted (GDPR/CAN-SPAM)
- [ ] Implementation roadmap provided

## Adaptation Signals

Flag for Stage 5-6 adaptation if:

- **Poor source quality** → Broaden industry definition
- **High extraction difficulty** → Focus on API-accessible sources
- **Limited free sources** → Budget discussion with client
- **Compliance concerns** → Emphasize opt-in data sources

## Output Format

```markdown
# Account Sourcing: {{client_company_name}}

Date: {{date}}
Searches Conducted: {{count}}

## Source Evaluation Matrix

| Source | Type | Quality | Cost | Volume | Fields | Difficulty |
| ------ | ---- | ------- | ---- | ------ | ------ | ---------- |
| ... | ... | X/10 | $ | ~N | [list] | easy/med/hard |

## Tiered Source Recommendations

### Primary Sources (Immediate Use)

[Top 5 sources with detailed profiles]

### Secondary Sources (Pipeline Growth)

[Next 5 sources]

### Experimental Sources (Test & Validate)

[High-potential but unproven options]

## Implementation Roadmap

| Step | Action | Source | Expected Output |
| ---- | ------ | ------ | --------------- |
| 1 | ... | ... | ... |

## Compliance Notes

[GDPR, CAN-SPAM, platform ToS considerations]

## Key Sources

[list of URLs used]

## Adaptation Notes for Stage 5

[keyword implications based on available data fields]
```
