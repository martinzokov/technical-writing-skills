---
name: technical-writing
description: Comprehensive technical writing skill combining Diátaxis for document structure and STE for sentence-level clarity.
---

# Technical Writing (Diátaxis + STE)

Use this skill for comprehensive technical writing guidance that combines:
- **Diátaxis**: Structure, organization, and document types
- **STE**: Sentence-level clarity and controlled language

## Two Levels of Concern

| Level | Framework | Questions Answered |
|-------|-----------|-------------------|
| **Document/Architecture** | Diátaxis | What type of document? How to organize? What goes where? |
| **Sentence/Paragraph** | STE | How to write clearly? What words to use? How long? |

## Workflow: Structure First, Then Clarity

### Phase 1: Determine Document Type (Diátaxis)

Ask the compass questions:
1. **Action or cognition?** (doing vs. knowing)
2. **Acquisition or application?** (study vs. work)

| Content... | Serves... | Type |
|------------|-----------|------|
| Guides action | Learning | Tutorial |
| Guides action | Working | How-to |
| Informs knowing | Working | Reference |
| Informs knowing | Learning | Explanation |

### Phase 2: Apply Type-Specific Structure (Diátaxis)

Each type has its own structure:

**Tutorial**: Learning journey → Steps with results → Achievement
**How-to**: Problem statement → Conditional steps → Verification
**Reference**: Systematic description → Tables/lists → Examples
**Explanation**: Context → Discussion → Connections

See individual Diátaxis skills for details on each type.

### Phase 3: Write Clear Sentences (STE)

Apply STE rules to every sentence:

#### For Procedures (How-to, Tutorial)
- One instruction per sentence
- Maximum 20 words per sentence
- Start with action verb or condition
- Active voice required
- Simple verb tenses only

#### For Descriptions (Reference, Explanation)
- Maximum 25 words per sentence
- Active voice preferred (passive OK if agent unknown)
- One topic per paragraph
- No more than 6 sentences per paragraph

#### Always
- Noun clusters ≤ 3 words
- Consistent terminology (one word = one meaning)
- Include all articles, verbs, subjects
- Use vertical lists for complex information

## Quick Decision Guide

```
START
  │
  ├─ Am I teaching someone new?
  │   └─ Yes → TUTORIAL (learning + action)
  │       • Guide them through doing
  │       • Control the environment
  │       • 20-word procedural sentences
  │
  ├─ Am I helping someone accomplish a task?
  │   └─ Yes → HOW-TO (working + action)
  │       • Address a real problem
  │       • Handle variations
  │       • 20-word procedural sentences
  │
  ├─ Am I documenting facts about the system?
  │   └─ Yes → REFERENCE (working + cognition)
  │       • Describe, don't instruct
  │       • Mirror system structure
  │       • 25-word descriptive sentences
  │
  └─ Am I building understanding?
      └─ Yes → EXPLANATION (learning + cognition)
          • Discuss the "why"
          • Make connections
          • 25-word descriptive sentences
```

## Combined Checklist

### Structure (Diátaxis)
- [ ] Document type identified correctly
- [ ] Structure matches type
- [ ] No blur between types (separate if mixed)
- [ ] Cross-references to related documents of other types

### Sentences (STE)
- [ ] Active voice used (passive only when needed)
- [ ] Simple verb tenses only
- [ ] One instruction per sentence (procedures)
- [ ] Word limits respected (20 procedural / 25 descriptive)
- [ ] All words included (no telegraphic style)
- [ ] Noun clusters ≤ 3 words

### Vocabulary (STE)
- [ ] Consistent terminology throughout
- [ ] No unnecessary synonyms
- [ ] Technical terms used correctly

### Format
- [ ] Vertical lists for complex items
- [ ] Clear headings matching content type
- [ ] Warnings before dangerous steps (procedures)

## Example: Complete Transformation

### Before (Mixed Content, Unclear Writing)

> ## The Configuration System
>
> Configuration is very important for your application. The configuration system that is included in our framework allows users to customize various aspects of application behavior. Settings can be defined in multiple formats including JSON, YAML, or environment variables which will be loaded automatically when the application initializes.
>
> To configure the application, you need to create a config file. The file can be placed in the root directory. First, create a file called config.json. Then add your settings. Settings that are added should follow the schema. The schema has been documented elsewhere. After you've finished adding settings, restart the application and your settings will be applied.
>
> Configuration values are merged from multiple sources according to priority rules, with environment variables taking precedence over file-based configuration values, which allows for flexible deployment scenarios.

### After (Separated by Type, STE-Compliant)

**Reference: Configuration Options**

> ## config.json
>
> Configuration file for application settings.
>
> **Location:** Project root directory
> **Format:** JSON
>
> ### Options
>
> | Key | Type | Default | Description |
> |-----|------|---------|-------------|
> | port | integer | 3000 | Server port |
> | debug | boolean | false | Enable debug mode |
>
> ### Priority Order
>
> Values load from multiple sources:
> 1. Environment variables (highest priority)
> 2. config.json
> 3. Default values (lowest priority)

**How-to: Configure Your Application**

> ## How to Configure the Application
>
> 1. Create a file named `config.json` in the project root.
> 2. Add your settings in JSON format:
>    ```json
>    { "port": 8080 }
>    ```
> 3. Restart the application.
> 4. Verify that your settings work correctly.
>
> For all options, see [Configuration Reference](./reference/config.md).

**Explanation: Understanding Configuration Priority**

> ## How Configuration Priority Works
>
> The configuration system loads values from multiple sources. This flexibility lets you manage settings differently across environments.
>
> Environment variables take priority over file settings. This design lets you override file-based defaults at deployment time. For example, you can set different database URLs for staging and production without changing files.
>
> File-based configuration provides a baseline. Teams can commit shared defaults while individuals override them locally.

## Related Skills

- **diataxis-classify**: Detailed guidance on classifying content
- **diataxis-tutorial**: Writing tutorials
- **diataxis-how-to**: Writing how-to guides
- **diataxis-reference**: Writing reference documentation
- **diataxis-explanation**: Writing explanation
- **diataxis-restructure**: Auditing and reorganizing existing docs
- **ste-write**: Detailed STE writing rules
- **ste-review**: Reviewing and rewriting for STE compliance
