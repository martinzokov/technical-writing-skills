---
name: diataxis-classify
description: Classify documentation content into one of Diátaxis's four forms (tutorial, how-to, reference, explanation) using the compass questions.
---

# Diátaxis Classification

Use this skill when you need to determine which of the four Diátaxis documentation forms a piece of content is or should be.

## The Four Forms

| Form | Purpose | User Need | Orientation |
|------|---------|-----------|-------------|
| Tutorial | Help users learn | Study (acquiring skill) | Learning-oriented |
| How-to Guide | Help users accomplish tasks | Work (applying skill) | Goal-oriented |
| Reference | Provide technical facts | Work (applying skill) | Information-oriented |
| Explanation | Build understanding | Study (acquiring skill) | Understanding-oriented |

## The Compass Questions

Ask these two questions about the content:

### Question 1: Action or Cognition?

- **Action**: Does the content guide what the user *does*? (practical steps, hands-on)
- **Cognition**: Does the content inform what the user *knows*? (facts, understanding)

### Question 2: Acquisition or Application?

- **Acquisition**: Does it serve learning/study? (gaining new skills)
- **Application**: Does it serve work? (using existing skills)

## Decision Matrix

| Content... | Serves user's... | Classification |
|------------|------------------|----------------|
| Informs action | Acquisition of skill | **Tutorial** |
| Informs action | Application of skill | **How-to Guide** |
| Informs cognition | Application of skill | **Reference** |
| Informs cognition | Acquisition of skill | **Explanation** |

## Classification Checklist

For the content in question, answer:

- [ ] Does the user follow step-by-step instructions? → Likely action-oriented
- [ ] Does the user read to understand or look up facts? → Likely cognition-oriented
- [ ] Is the user a learner encountering this for the first time? → Likely acquisition
- [ ] Is the user already competent and trying to get work done? → Likely application

## Quick Recognition Patterns

**Tutorial signs:**
- "In this tutorial, we will..."
- Carefully controlled environment
- Learning by doing
- No real-world stakes

**How-to guide signs:**
- "How to [accomplish X]"
- Addresses a real problem
- Assumes competence
- Conditional steps (if this, then that)

**Reference signs:**
- Tables, lists, specifications
- Neutral, factual tone
- Structure mirrors the product
- Consulted, not read

**Explanation signs:**
- "Why does X work this way?"
- Discusses context, history, alternatives
- Can include opinions
- Read away from the keyboard

## Common Misclassifications

| Mistake | Reality | Fix |
|---------|---------|-----|
| Tutorial labeled "How-to" | Teaching disguised as task guidance | Check: Is user learning or working? |
| Reference mixed with explanation | Facts interrupted by discussion | Separate "what is" from "why" |
| How-to bloated with explanation | Practical guide slowed by theory | Link to explanation; don't inline |
| Explanation disguised as tutorial | Theory masquerading as hands-on | Add actual exercises or move to explanation |

## Example Classification

**Before (unclear):**
> "The Config class manages application settings. First, import it. Settings are important because they control behavior. Here's how to set a value..."

**After analysis:**
- "manages application settings" → Reference (describing)
- "First, import it" → Could be tutorial or how-to
- "Settings are important because..." → Explanation
- Mixed content needs separation

**Classified into:**
- Reference: "The Config class manages application settings. It exposes methods: get(), set(), load()."
- How-to: "How to configure your application: 1. Import Config..."
- Explanation: "Why centralized configuration matters: ..."
