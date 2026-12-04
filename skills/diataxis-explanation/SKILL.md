---
name: diataxis-explanation
description: Write or review explanation content that builds understanding through discussion, context, and background following Diátaxis principles.
---

# Writing Explanation (Diátaxis)

Use this skill when writing or reviewing explanation—understanding-oriented content that illuminates concepts.

## What Makes Explanation

Explanation:
- Deepens understanding of a subject
- Provides context, background, and reasoning
- Serves users who are studying (acquiring skill)
- Can be read away from the keyboard

Explanation answers "Why?" and "Can you tell me about...?"

## Explanation Characteristics

| Attribute | Explanation | Not Explanation |
|-----------|-------------|-----------------|
| Purpose | Build understanding | Describe facts or guide action |
| Tone | Discursive, reflective | Neutral or directive |
| Reading context | Away from work | While working |
| Structure | Thematic, conceptual | Mirrors system or task |

## Explanation Principles

### 1. Make Connections
Link ideas together and to the broader context:

**Good:** "Connection pooling relates to the broader problem of resource management in distributed systems, similar to how thread pools manage CPU resources."

**Bad:** Isolated description without connecting to related concepts.

### 2. Provide Context
Include history, design decisions, and constraints:

**Good:** "We chose eventual consistency because our users are geographically distributed and latency matters more than immediate consistency for this use case."

**Bad:** Stating facts without explaining why things are the way they are.

### 3. Discuss the Subject
Circle around the topic from multiple angles:

**Good:** Examine trade-offs, alternatives considered, and when this approach works vs. when it doesn't.

**Bad:** One-dimensional treatment that ignores complexity.

### 4. Admit Opinion and Perspective
Acknowledge that understanding involves viewpoints:

**Good:** "Many developers prefer this approach because... However, critics argue that..."

**Bad:** Pretending there's only one valid perspective.

### 5. Stay Bounded
Explanation can expand endlessly; set clear scope:

**Good:** "This article covers why we use message queues. For how to configure them, see the how-to guide."

**Bad:** Trying to explain everything about a topic in one article.

## Explanation Structure Template

```markdown
# [About/Understanding] [Topic]

[Opening that frames why this topic matters and what understanding it provides]

## Background
[Historical context, how we got here, what problem this solves]

## How It Works
[Conceptual explanation—not step-by-step instructions, but the mental model]

## Why This Approach
[Design decisions, trade-offs, what alternatives exist]

## When to Use (and When Not To)
[Guidance on applicability, limitations, edge cases]

## Common Misconceptions
[Correct misunderstandings that readers often have]

## Further Reading
- [Related explanation topics]
- [How-to guides for practical application]
- [Reference for technical details]
```

## Explanation Language Patterns

| Use | Avoid |
|-----|-------|
| "The reason for X is..." | "Do X" |
| "This approach works well when..." | "Always use X" |
| "An alternative would be..." | Presenting one option as the only option |
| "Consider the case where..." | Ignoring edge cases |
| "Historically, this emerged because..." | Presenting current state without context |

## Explanation Topics (Examples)

Good explanation topics:
- "Understanding authentication vs. authorization"
- "Why we chose microservices (and when we wouldn't)"
- "The philosophy behind our API design"
- "How caching strategies affect consistency"

These invite exploration and discussion.

## Explanation Review Checklist

- [ ] Addresses "why" or "can you tell me about"
- [ ] Provides context (history, constraints, decisions)
- [ ] Makes connections to related concepts
- [ ] Considers multiple perspectives or trade-offs
- [ ] Discusses when approach applies (and doesn't)
- [ ] Clearly bounded scope
- [ ] No step-by-step instructions (link to how-to)
- [ ] No raw specifications (link to reference)
- [ ] Could be read away from keyboard
- [ ] Title works with implicit "About:" prefix

## Before/After Example

**Before (reference disguised as explanation):**
> ## About the Cache
>
> The cache stores key-value pairs. Keys are strings. Values can be any serializable type. The `get` method retrieves values. The `set` method stores values. TTL can be set per key.

**After (true explanation):**
> ## Understanding the Caching Strategy
>
> Our application uses a cache to reduce database load and improve response times. But caching introduces complexity: stale data, cache invalidation, and memory constraints all require careful consideration.
>
> ### Why Cache at All?
> Database queries have inherent latency—network round-trips, query parsing, disk access. For data that changes infrequently but is read often (like user profiles), caching eliminates repeated work.
>
> ### The Trade-off: Freshness vs. Speed
> Cached data might be stale. We've chosen a TTL-based approach: data expires after a fixed time, balancing freshness against cache hit rates. For our use case, users tolerate seeing slightly outdated profile information if it means pages load in 50ms instead of 500ms.
>
> ### When Caching Hurts
> Caching works poorly when:
> - Data changes frequently (high invalidation overhead)
> - Every request is unique (low hit rate)
> - Memory is constrained (eviction thrashing)
>
> For the specifics of cache configuration, see [Cache Reference](../reference/cache.md).
> For setup instructions, see [How to Configure Caching](../how-to/caching.md).
