---
name: diataxis-restructure
description: Audit an existing documentation set and propose an iterative restructure following Diátaxis principles.
---

# Restructuring Documentation (Diátaxis)

Use this skill when auditing existing documentation and planning a restructure toward the Diátaxis model.

## The Iterative Workflow

Diátaxis restructuring is incremental, not big-bang:

1. Look at what exists right now
2. Ask: could this be improved?
3. Identify one small improvement
4. Make that change
5. Repeat

## Audit Process

### Step 1: Inventory Current Documentation

Create a simple inventory:

| Document | Current Label | Content Type (actual) | Issues |
|----------|---------------|----------------------|--------|
| "Getting Started" | Tutorial | Mixed tutorial + reference | Needs separation |
| "API Reference" | Reference | Pure reference | OK |
| "Configuration Guide" | Guide | How-to + explanation mixed | Needs separation |

### Step 2: Classify Each Document

For each document, use the compass questions:

1. **Action or cognition?** Does it guide doing or inform knowing?
2. **Acquisition or application?** Does it serve study or work?

Mark the actual content type, not what the title claims.

### Step 3: Identify Blur

Common blur patterns to look for:

| Symptom | Likely Problem | Fix |
|---------|----------------|-----|
| "Tutorial" that assumes competence | How-to mislabeled | Rename, or add true tutorial |
| Reference with lengthy explanations | Reference + explanation mixed | Extract explanation |
| How-to that teaches fundamentals | Tutorial disguised as how-to | Create separate tutorial |
| Explanation with step-by-step instructions | Explanation + how-to mixed | Extract how-to |
| "Guide" that does everything | Catch-all document | Split by type |

### Step 4: Identify Gaps

Check for missing quadrants:

- [ ] **Tutorials**: Can a newcomer learn by doing?
- [ ] **How-to guides**: Can a user accomplish common tasks?
- [ ] **Reference**: Can a user look up any technical detail?
- [ ] **Explanation**: Can a user understand the why?

### Step 5: Prioritize Changes

Consider:
- User impact (what's causing the most confusion?)
- Effort (what's easiest to fix?)
- Dependencies (what blocks other improvements?)

## Restructure Report Template

```markdown
# Documentation Audit: [Project Name]

## Executive Summary
[One paragraph: current state, main issues, recommended priority]

## Inventory

### Tutorials (Learning-oriented)
| Document | Status | Notes |
|----------|--------|-------|
| [name] | Missing / Exists / Needs work | [details] |

### How-to Guides (Goal-oriented)
| Document | Status | Notes |
|----------|--------|-------|
| [name] | Missing / Exists / Needs work | [details] |

### Reference (Information-oriented)
| Document | Status | Notes |
|----------|--------|-------|
| [name] | Missing / Exists / Needs work | [details] |

### Explanation (Understanding-oriented)
| Document | Status | Notes |
|----------|--------|-------|
| [name] | Missing / Exists / Needs work | [details] |

## Key Issues

### 1. [Issue title]
**Current state:** [What's wrong]
**Impact:** [Who's affected and how]
**Recommendation:** [What to do]

### 2. [Issue title]
...

## Recommended Sequence

1. **First:** [Quick win with high impact]
2. **Then:** [Next priority]
3. **Later:** [Lower priority items]

## Structural Recommendations
[Proposed navigation/organization if needed]
```

## Common Restructure Patterns

### Pattern: The Monolithic "Guide"

**Before:**
```
docs/
  user-guide.md  (2000 lines of everything)
```

**After:**
```
docs/
  tutorials/
    getting-started.md
  how-to/
    deploy.md
    configure.md
  reference/
    api.md
    config-options.md
  explanation/
    architecture.md
```

### Pattern: Reference-Heavy Documentation

**Before:** Comprehensive API reference, nothing else.

**After:** Add a simple tutorial, top 5 how-to guides, and "Understanding our API design" explanation.

### Pattern: Tutorial Tunnel

**Before:** Everything is a tutorial, even for experienced users.

**After:** Keep one good tutorial; convert the rest to how-to guides and reference.

## Restructure Checklist

- [ ] Inventoried all existing documentation
- [ ] Classified actual content (not titles)
- [ ] Identified mixed/blurred documents
- [ ] Identified gaps in each quadrant
- [ ] Prioritized changes by impact and effort
- [ ] Proposed incremental migration path
- [ ] Suggested navigation structure
- [ ] No big-bang rewrites proposed

## Principles for Success

1. **Start small**: One document, one improvement
2. **Preserve value**: Extract and reorganize; don't delete working content
3. **Fix blur first**: Separating mixed content often reveals gaps
4. **Link across types**: Each document should reference related content in other quadrants
5. **Iterate**: Perfect structure emerges over time, not upfront
