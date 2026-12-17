---
name: gtm-icp-validation
description: Develops precise ICPs with persona profiles, pain points, and buying behaviors. Use after TAM mapping to define target decision-makers with specific triggers and message angles.
---

# Stage 3: ICP Validation

**Search Minimum:** 20-30 searches for persona research, pain validation, buying behavior

## Input Contract

```yaml
required:
  - prioritized_segments: list[object]  # From Stage 2
      - segment_name: string
      - naics_code: string
      - priority_score: int
  - adoption_readiness: dict[segment_name, enum]
optional:
  - segment_specific_pains: dict[segment_name, list[string]]
```

## Output Contract

```yaml
produces:
  personas: list[object]
    - title_variations: list[string]
    - department: string
    - seniority: enum[C-level, VP, Director, Manager]
    - primary_pains: list[string]
    - pain_triggers: list[string]
    - buying_behavior: string
    - decision_criteria: list[string]
    - common_objections: list[string]
  pain_qualified_segments: list[object]
    - segment_name: string
    - common_pain: string
    - pain_triggers: list[string]
    - message_angle: string
    - impact_quantification: string
  search_log:
    total_searches: int
    key_sources: list[string]
```

## Execution Prompt

Develop precise ICPs for **{{client_company_name}}** using the TAM analysis from Stage 2.

### Research Sequence

**Phase 1: Persona Discovery (10-15 searches)**

For each top-priority industry segment, identify the 3 most-qualified decision-maker personas.

Search queries:

- `{{job_title}} responsibilities {{industry}}`
- `{{job_title}} day in the life`
- `{{job_title}} challenges 2025`
- `who buys {{solution_category}} in {{industry}}`
- `{{industry}} buying committee structure`

**Phase 2: Pain Point Validation (10-15 searches)**

For each persona, validate and quantify pain points.

Search queries:

- `{{job_title}} biggest frustrations`
- `{{industry}} {{pain_point}} statistics`
- `cost of {{problem}} for {{industry}}`
- `{{job_title}} job postings {{industry}}` (for pain signals)

### Persona Development Framework

For each decision-maker persona:

**Professional Profile**

- Job titles and variations (include C-suite, VP, Director, Manager)
- Reporting structure
- Daily pain points that influence decisions
- Key results they're measured on

**Psychographic Profile**

- Role tenure and experience level
- Technology adoption behavior
- Information sources and influences
- Risk tolerance

**Pain Point Analysis**

| Pain Type | Description | Quantification |
| --------- | ----------- | -------------- |
| Business Pains | Key frustrations and inefficiencies | $ impact |
| Time Pains | Growth obstacles and time drains | Hours lost |
| Risk Pains | Compliance, security, operational | Exposure level |
| Financial Pains | Budget constraints and ROI pressure | Budget % |

**Buying Behavior Analysis**

- Research process and information sources
- Decision criteria and weightings
- Budget authority and approval process
- Common objections and concerns
- Competitive alternatives considered

### High-Quality Prospect Profile

For each segment-persona combination, define:

| Factor | Criteria |
| ------ | -------- |
| Target Account Size | Revenue range, employee count |
| Common Pains | Specific shared challenges |
| Killer Triggers | Events that imply intent |
| Impact Quantification | Business cost of unsolved problem |
| Readiness Signals | Timeline pressure indicators |
| Objection Patterns | Top 4 objections to prepare for |

## Quality Checklist

Before completing Stage 3, verify:

- [ ] 20+ searches conducted for persona/role research
- [ ] Minimum 3 personas per top segment
- [ ] Title variations captured (5+ per persona)
- [ ] Pain points quantified with business impact
- [ ] Buying behavior documented per persona
- [ ] Pains are persona-true (not generic)
- [ ] Pain triggers are specific and actionable
- [ ] Objections identified (minimum 3 per persona)
- [ ] Message angles map to specific pains

## Adaptation Signals

Flag for Stages 4-6 adaptation if:

- **Weak pain points** → Add more research loops before proceeding
- **Unclear decision-makers** → Research org charts and buying committees
- **Long buying cycles** → Emphasize nurture-focused messaging in Stage 6
- **Multiple stakeholders** → Develop messaging for each in buying committee

## Output Format

```markdown
# ICP Validation: {{client_company_name}}

Date: {{date}}
Searches Conducted: {{count}}

## Persona Profiles

### Persona 1: [Title]

**Professional Profile**

- Title Variations: [list]
- Department:
- Seniority:
- Reports To:
- Key Results:

**Pain Points**

| Pain | Type | Business Impact | Trigger |
| ---- | ---- | --------------- | ------- |
| ... | ... | ... | ... |

**Buying Behavior**

- Research Sources:
- Decision Criteria:
- Budget Authority:
- Approval Process:
- Common Objections:

**Message Angle:** [recommended approach]

[Repeat for each persona]

## Pain-Qualified Segments

| Segment | Primary Pain | Triggers | Message Angle | Impact |
| ------- | ------------ | -------- | ------------- | ------ |
| ... | ... | ... | ... | ... |

## Key Sources

[list of URLs used]

## Adaptation Notes for Stages 4-6

[specific guidance for sourcing, keywords, and messaging]
```
