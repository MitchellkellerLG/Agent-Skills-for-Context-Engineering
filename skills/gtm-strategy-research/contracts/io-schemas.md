---
name: gtm-io-schemas
description: Input/output contracts for all GTM strategy stages. Reference when debugging stage connections or validating data flow.
---

# GTM Strategy I/O Contracts

Defines the data contracts between stages for reliable orchestration.

## Stage Dependency Graph

```
Stage 1 (Market Research)
    │
    └──► Stage 2 (TAM Mapping)
             │
             └──► Stage 3 (ICP Validation)
                      │
                      ├──► Stage 4 (Account Sourcing)
                      │
                      ├──► Stage 5 (Keywords)
                      │
                      └──► Stage 6 (Messaging via cold-email-v2)
```

## Contract Definitions

### Initial Input (Client Context)

```yaml
client_context:
  required:
    - client_company_name: string
  optional:
    - client_website: string
    - known_competitors: list[string]
    - target_industries: list[string]
    - existing_research: string
    - specific_questions: list[string]
```

### Stage 1 Output → Stage 2 Input

```yaml
stage_1_to_stage_2:
  required:
    - market_segments: list[string]
    - tam_estimate: string
    - competitive_density: enum[low, medium, high]
    - industry_terminology: list[string]
  optional:
    - regulatory_factors: list[string]
    - buyer_journey_notes: string
```

### Stage 2 Output → Stage 3 Input

```yaml
stage_2_to_stage_3:
  required:
    - prioritized_segments: list[object]
        - segment_name: string
        - naics_code: string
        - priority_score: int (1-10)
        - market_size: string
    - adoption_readiness: dict[segment_name, enum[early, mainstream, laggard]]
  optional:
    - segment_specific_pains: dict[segment_name, list[string]]
```

### Stage 3 Output → Stages 4, 5, 6 Input

```yaml
stage_3_to_stage_456:
  required:
    - personas: list[object]
        - title_variations: list[string]
        - department: string
        - primary_pains: list[string]
        - buying_behavior: string
    - pain_qualified_segments: list[object]
        - segment_name: string
        - common_pain: string
        - pain_triggers: list[string]
        - message_angle: string
  optional:
    - objections: list[string]
    - buying_timeline: string
```

### Stage 4 Output → Stage 6 Input

```yaml
stage_4_to_stage_6:
  required:
    - recommended_sources: list[object]
        - source_name: string
        - data_quality_score: int (1-10)
        - estimated_volume: int
    - data_availability_notes: string
  optional:
    - enrichment_fields_available: list[string]
```

### Stage 5 Output → Stage 6 Input

```yaml
stage_5_to_stage_6:
  required:
    - keyword_sets: list[object]
        - tier: enum[broad, precision, ultra_targeted]
        - keywords: list[string]
        - estimated_match_rate: string
  optional:
    - title_variations: list[string]
    - industry_terms: list[string]
```

### Stage 6 Final Output (from cold-email-v2)

```yaml
stage_6_output:
  required:
    - email_scripts: list[object]
        - persona: string
        - industry: string
        - pain_point: string
        - subject_line: string
        - body: string
        - word_count: int
        - variables_used: list[string]
  optional:
    - personalization_ideas: list[object]
    - reasoning_summary: string
```

## Validation Rules

### Required Field Checks

Before advancing to next stage, validate:

1. All `required` fields are populated
2. List fields have minimum entries:
   - Stage 1 competitors: minimum 3
   - Stage 2 segments: minimum 5
   - Stage 3 personas: minimum 3
   - Stage 5 keywords: minimum 30 per tier

### Type Validation

- Scores must be integers in valid range (1-10)
- NAICS codes must match format (2-6 digits)
- Enums must match allowed values

### Cross-Stage Consistency

- Stage 3 personas must map to Stage 2 segments
- Stage 5 keywords must include Stage 3 title variations
- Stage 6 messaging must reference Stage 3 pain points

## State File Format

Store accumulated state in `research/[client]/gtm-research-state.md`:

```markdown
# GTM Research State: [Client Name]

## Client Context
[Original inputs]

## Stage 1: Market Research
**Status:** Complete | In Progress | Pending
**Searches:** X/30-50
[Outputs in contract format]

## Stage 2: TAM Mapping
**Status:** Complete | In Progress | Pending
**Searches:** X/20-30
[Outputs in contract format]

[Continue for all stages...]

## Adaptation Log
- [Date]: [Decision made based on outputs]

## Search Log
| Query | Source | Key Finding |
| ----- | ------ | ----------- |
```
