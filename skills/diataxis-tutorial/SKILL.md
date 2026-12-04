---
name: diataxis-tutorial
description: Write or review tutorials that teach through guided, hands-on learning experiences following Diátaxis principles.
---

# Writing Tutorials (Diátaxis)

Use this skill when writing or reviewing tutorials—learning-oriented content that teaches through doing.

## What Makes a Tutorial

A tutorial is a **lesson** that:
- Takes the learner through a hands-on experience
- Guides them to build something meaningful
- Builds confidence through achievable success
- Teaches by doing, not by telling

The teacher is responsible for the learner's success. The learner's only job is to follow instructions.

## Tutorial Principles

### 1. Show Where They're Going
Tell learners upfront what they'll accomplish:

**Good:** "In this tutorial, you'll build a task manager that saves to a database. You'll learn about routes, models, and templates."

**Bad:** "In this tutorial you will learn about web frameworks." (vague, no concrete outcome)

### 2. Deliver Results Early and Often
Every step should produce a visible, meaningful result:

**Good:** "Run the server. You should see 'Welcome!' in your browser."

**Bad:** Ten configuration steps before anything visible happens.

### 3. Maintain a Narrative of Expected Outcomes
Reduce learner anxiety by confirming they're on track:

**Good:** "Your terminal should show three lines ending with 'Ready'. If you see an error about ports, check that nothing else is using port 3000."

**Bad:** "Run the command." (no confirmation of success)

### 4. Point Out What to Notice
Direct attention to important details:

**Good:** "Notice how the prompt changed from `$` to `(venv)$`—this confirms the virtual environment is active."

**Bad:** Assuming learners will notice environmental changes.

### 5. Minimize Explanation
Brief context only; link to deeper explanation:

**Good:** "We use HTTPS because it's secure. (See 'Understanding HTTPS' for details.)"

**Bad:** Three paragraphs explaining TLS handshakes mid-tutorial.

### 6. Stay Concrete and Specific
Focus on this action, this result, right now:

**Good:** "In `app.py`, add this line after the imports: `app = Flask(__name__)`"

**Bad:** "You'll need to initialize your framework instance somewhere appropriate."

### 7. Ignore Options and Alternatives
One clear path only:

**Good:** "Create a file named `config.json`."

**Bad:** "You can use JSON, YAML, or TOML for configuration. If you prefer YAML..."

### 8. Aspire to Perfect Reliability
Every instruction must work for every learner:

- Test the tutorial end-to-end
- Pin dependency versions
- Provide exact expected output
- Handle common environment differences

## Tutorial Structure Template

```markdown
# Tutorial: [Build/Create] [Something Concrete]

In this tutorial, you'll [specific outcome]. Along the way, you'll [skills/concepts encountered].

## Prerequisites
- [Specific requirement with version]
- [Another requirement]

## What You'll Build
[Brief description with screenshot or diagram if helpful]

## Step 1: [Action verb] [specific thing]

[1-2 sentence context if needed]

[Exact instruction]

You should see:
```
[Expected output]
```

## Step 2: [Next action]
...

## What You've Accomplished
You've built [thing]. You've learned [skills]. Next, explore:
- [Link to how-to guide for real use]
- [Link to explanation for deeper understanding]
```

## Tutorial Language Patterns

| Use | Avoid |
|-----|-------|
| "We will..." (inclusive) | "You should know that..." |
| "Run this command" (direct) | "You might want to run..." |
| "You should see..." | "The output varies..." |
| "Notice that..." | Assuming observation |
| "Let's..." | "One could..." |

## Tutorial Review Checklist

- [ ] Clear outcome stated at the start
- [ ] Every step produces observable results
- [ ] Expected output shown for each step
- [ ] No unexplained errors possible
- [ ] Minimal explanation (links for depth)
- [ ] No choices or alternatives
- [ ] Tested end-to-end recently
- [ ] Prerequisites explicit and versioned
- [ ] Accomplishment celebrated at end

## Before/After Example

**Before (problematic):**
> Install Flask. Flask is a micro web framework written in Python. It was created by Armin Ronacher. You can install it with pip, or conda if you prefer. After installation, you'll need to create an application.

**After (tutorial-appropriate):**
> Install Flask:
> ```
> pip install flask==2.3.0
> ```
> You should see "Successfully installed flask-2.3.0". If you see a permissions error, add `--user` to the command.
