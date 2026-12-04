---
name: diataxis-how-to
description: Write or review how-to guides that help competent users accomplish specific real-world tasks following Diátaxis principles.
---

# Writing How-To Guides (Diátaxis)

Use this skill when writing or reviewing how-to guides—goal-oriented content that helps users accomplish tasks.

## What Makes a How-To Guide

A how-to guide:
- Addresses a real-world goal or problem
- Serves an already-competent user
- Provides practical directions
- Focuses on work, not learning

The user knows what they want; the guide shows them how to get it done.

## How-To vs Tutorial

| How-To Guide | Tutorial |
|--------------|----------|
| User is working | User is learning |
| Real-world problem | Controlled exercise |
| Assumes competence | Builds competence |
| Branches and conditions | Single linear path |
| User responsible for success | Teacher responsible |

## How-To Principles

### 1. Address a Real Problem
Frame around what users actually need to do:

**Good:** "How to migrate your database without downtime"

**Bad:** "Using the migrate command" (tool-focused, not goal-focused)

### 2. Assume Competence
Don't explain basics; trust the user:

**Good:** "Add the middleware to your pipeline."

**Bad:** "Middleware is software that runs between... First, let's understand what a pipeline is..."

### 3. Provide Actionable Steps
Clear instructions that guide action:

**Good:** "To enable caching: 1. Open `config.yaml` 2. Set `cache.enabled: true` 3. Restart the service"

**Bad:** "Caching can be enabled through configuration."

### 4. Handle Real-World Complexity
Address conditions, branches, and variations:

**Good:** "If you're using PostgreSQL, add `pg_dump` to your backup script. For MySQL, use `mysqldump` instead."

**Bad:** Pretending every user's situation is identical.

### 5. Omit the Unnecessary
Include only what's needed for this task:

**Good:** Link to reference for complete options.

**Bad:** Listing every flag when only two are relevant.

### 6. Seek Flow
Order steps to match how users think and work:

**Good:** Complete one logical phase before starting another.

**Bad:** Jumping between contexts, files, or tools unnecessarily.

### 7. Name It Clearly
Title should state exactly what the guide achieves:

**Good:** "How to configure HTTPS with Let's Encrypt"

**Bad:** "SSL/TLS Configuration" (might be reference, explanation, or how-to)

## How-To Structure Template

```markdown
# How to [Accomplish Specific Goal]

This guide shows you how to [goal] when [situation/context].

## Prerequisites
- [What must already be in place]

## Steps

### 1. [First action]
[Direct instruction]

If [condition], [alternative instruction].

### 2. [Second action]
[Direct instruction]

### 3. [Verify/Complete]
[How to confirm success]

## Troubleshooting

### [Common problem 1]
[Solution]

### [Common problem 2]
[Solution]

## Related
- [Reference for full options]
- [Explanation of why this approach]
```

## How-To Language Patterns

| Use | Avoid |
|-----|-------|
| "To [goal], do [action]" | "You might want to..." |
| "If [condition], then [action]" | Teaching why the condition exists |
| "See [reference] for options" | Listing all options inline |
| Imperative mood | Passive voice |

## How-To Review Checklist

- [ ] Title names a specific goal
- [ ] Addresses a real user need (not tool capability)
- [ ] Assumes user competence
- [ ] Steps are actionable (verbs, not descriptions)
- [ ] Handles common variations/conditions
- [ ] Includes verification of success
- [ ] Troubleshooting for likely problems
- [ ] No tutorial-style teaching
- [ ] No inline explanations (link instead)
- [ ] Concise—only what's needed for this task

## Before/After Example

**Before (too tutorial-like):**
> Let's learn how to set up logging. Logging is important because it helps you debug problems. First, we'll understand the logging levels. DEBUG is for detailed information...
>
> Now, let's configure our first logger. Create a file called `logging.conf`. This file tells the system how to handle logs.

**After (proper how-to):**
> ## How to Configure Application Logging
>
> To enable logging:
>
> 1. Create `logging.conf`:
> ```ini
> [logger_root]
> level=INFO
> handlers=file
>
> [handler_file]
> class=FileHandler
> args=('app.log',)
> ```
>
> 2. Load the config at startup:
> ```python
> logging.config.fileConfig('logging.conf')
> ```
>
> 3. Verify by checking that `app.log` is created when your application runs.
>
> For all configuration options, see the [logging reference](./reference/logging.md).
> For why these defaults, see [Understanding log levels](./explanation/logging.md).
