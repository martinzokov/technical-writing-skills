---
name: ste-review
description: Review and rewrite existing technical text to comply with ASD-STE100 Simplified Technical English, with checklist and report format.
---

# Reviewing Text for STE Compliance

Use this skill to review existing technical text and rewrite it to follow Simplified Technical English rules.

## Review Process

### Step 1: Classify the Text

Determine whether each section is:
- **Procedural**: Instructions that tell the reader to do something
- **Descriptive**: Explanations of how something works or is constructed

This determines your sentence length limit (20 vs 25 words).

### Step 2: Apply the Checklist

For each sentence, verify:

#### Sentence Structure
- [ ] One instruction per sentence (procedures)
- [ ] One topic per paragraph
- [ ] Sentence within word limit (20 procedural / 25 descriptive)
- [ ] No omitted articles, verbs, or subjects

#### Voice and Verbs
- [ ] Active voice used
- [ ] Simple tense (present, past, future, or imperative)
- [ ] No complex verb constructions (would have been, has been doing)
- [ ] -ing forms only as technical nouns

#### Nouns and Word Choice
- [ ] Noun clusters ≤ 3 words
- [ ] Consistent terminology (one word per meaning)
- [ ] No unnecessary synonyms

#### Procedures Specifically
- [ ] Each instruction starts with action verb or condition
- [ ] Warnings/cautions precede the dangerous step
- [ ] Complex sequences use numbered lists

### Step 3: Flag Issues

Mark issues with severity:

| Severity | Meaning | Example |
|----------|---------|---------|
| **Critical** | Could cause misunderstanding | Ambiguous instruction |
| **Major** | Violates core STE rule | Passive voice in procedure |
| **Minor** | Style/preference | Slightly long sentence |

### Step 4: Rewrite

Apply fixes systematically, preserving technical accuracy.

## Review Report Template

```markdown
# STE Compliance Review

**Document:** [document name]
**Reviewer:** [name]
**Date:** [date]

## Summary
- **Sections reviewed:** [number]
- **Issues found:** [critical/major/minor counts]
- **Overall compliance:** [percentage or rating]

## Issues by Category

### Sentence Structure
| Location | Issue | Severity | Original | Suggested |
|----------|-------|----------|----------|-----------|
| §2.1 | Over word limit | Major | [text] | [rewrite] |

### Voice and Verbs
| Location | Issue | Severity | Original | Suggested |
|----------|-------|----------|----------|-----------|
| §3.4 | Passive voice | Major | [text] | [rewrite] |

### Vocabulary
| Location | Issue | Severity | Original | Suggested |
|----------|-------|----------|----------|-----------|
| Throughout | Inconsistent term | Minor | begin/start | Use "start" |

## Recommendations
1. [Priority fix]
2. [Secondary fix]
3. [General improvement]
```

## Common Issues and Fixes

### Issue: Passive Voice

**Original:**
> The filter should be replaced when the indicator light is illuminated.

**Fixed:**
> Replace the filter when the indicator light comes on.

### Issue: Complex Verb Construction

**Original:**
> The system will have been running for 30 minutes before the test can be started.

**Fixed:**
> Let the system run for 30 minutes. Then start the test.

### Issue: Multiple Instructions in One Sentence

**Original:**
> Open the access panel, disconnect the electrical connector, and remove the filter assembly.

**Fixed:**
> 1. Open the access panel.
> 2. Disconnect the electrical connector.
> 3. Remove the filter assembly.

### Issue: Long Noun Cluster

**Original:**
> engine fuel system check valve assembly replacement procedure

**Fixed:**
> procedure to replace the check valve in the engine fuel system

### Issue: Over Word Limit

**Original (32 words):**
> Before you can start the calibration procedure, you must make sure that the system has been powered on for at least fifteen minutes to allow all components to reach their normal operating temperature.

**Fixed (two sentences):**
> Let the system warm up for 15 minutes before calibration. This lets all components reach normal operating temperature.

### Issue: -ing Form as Verb

**Original:**
> The technician was removing the cover while holding the bracket.

**Fixed:**
> The technician removed the cover. At the same time, the technician held the bracket.

### Issue: Omitted Words

**Original:**
> Install filter in housing.

**Fixed:**
> Install the filter in the housing.

### Issue: Inconsistent Terminology

**Original:**
> Start the engine. Begin the warm-up cycle. Initiate the diagnostic test.

**Fixed:**
> Start the engine. Start the warm-up cycle. Start the diagnostic test.

## Quick Reference: Sentence Transformations

| Pattern | Before | After |
|---------|--------|-------|
| Passive → Active | "The bolt is tightened" | "Tighten the bolt" |
| Complex → Simple | "has been operating" | "operated" |
| Combined → Separate | "X and Y and Z" | "X. Y. Z." |
| Noun cluster → Phrase | "A B C D" | "D of the A B C" |
| -ing verb → Simple | "while doing X" | "do X, then" |

## Verification Checklist

After rewriting, confirm:

- [ ] Technical meaning preserved exactly
- [ ] No new ambiguity introduced
- [ ] Sentence limits respected
- [ ] Active voice used
- [ ] Simple verbs only
- [ ] One instruction per sentence
- [ ] All words included (no telegraphic style)
- [ ] Consistent terminology
- [ ] Safety warnings properly positioned
