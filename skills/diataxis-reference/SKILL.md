---
name: diataxis-reference
description: Write or review technical reference documentation that describes systems accurately and completely following Diátaxis principles.
---

# Writing Reference Documentation (Diátaxis)

Use this skill when writing or reviewing reference material—information-oriented content that describes systems factually.

## What Makes Reference

Reference documentation:
- Contains technical descriptions and facts
- Serves users who are working (applying skill)
- Is consulted, not read
- Remains neutral and authoritative

Reference is like a map—it describes the territory so users can navigate it themselves.

## Reference Characteristics

| Attribute | Reference | Not Reference |
|-----------|-----------|---------------|
| Tone | Neutral, factual | Persuasive, opinionated |
| Structure | Mirrors the system | Follows narrative logic |
| Reading style | Consulted, skimmed | Read sequentially |
| Purpose | Describe what is | Explain why or guide how |

## Reference Principles

### 1. Describe, Only Describe
State facts without interpretation:

**Good:** "The `timeout` parameter accepts an integer representing seconds. Default: 30."

**Bad:** "You'll want to set a reasonable timeout. 30 seconds is usually good, but you might need more for slow networks."

### 2. Be Accurate and Complete
Every fact must be correct. Missing information is a gap:

**Good:** Document all parameters, including edge cases.

**Bad:** "There are several other options available."

### 3. Be Consistent
Use identical patterns throughout:

**Good:** Every function documented with same sections: signature, parameters, returns, raises, example.

**Bad:** Some functions have examples, others don't. Parameter order varies.

### 4. Mirror the System Structure
Documentation architecture should reflect code architecture:

**Good:** If `auth.users.create()` exists, document it under Auth > Users > create.

**Bad:** Organizing by task ("Creating things") rather than by structure.

### 5. Provide Examples
Show, don't just tell:

**Good:**
```python
client.get("/users", timeout=10)  # Returns after 10 seconds max
```

**Bad:** "Pass an integer to the timeout parameter."

### 6. Warn Where Necessary
Flag dangers, requirements, and constraints:

**Good:** "Warning: This operation cannot be undone."

**Bad:** Assuming users will discover constraints themselves.

## Reference Structure Template

### For an API/Function:

```markdown
## function_name

[One-line description]

### Signature
```
function_name(param1, param2, **kwargs)
```

### Parameters
| Name | Type | Required | Description |
|------|------|----------|-------------|
| param1 | str | Yes | Description |
| param2 | int | No | Description. Default: 10 |

### Returns
`ReturnType` — Description of return value.

### Raises
- `ValueError` — When param1 is empty
- `ConnectionError` — When server unreachable

### Example
```python
result = function_name("hello", 5)
```

### Notes
- [Any constraints or special behavior]
```

### For a Configuration Option:

```markdown
## option_name

**Type:** string
**Default:** `"auto"`
**Environment variable:** `APP_OPTION_NAME`

Description of what this option controls.

### Valid Values
- `"auto"` — System decides
- `"always"` — Always enabled
- `"never"` — Always disabled
```

## Reference Language Patterns

| Use | Avoid |
|-----|-------|
| "Returns X" | "This will give you X" |
| "Accepts string or int" | "You can pass either..." |
| "Default: 30" | "By default, this is set to 30, which is usually fine" |
| "Raises ValueError if empty" | "Be careful not to pass empty values" |

## Reference Review Checklist

- [ ] Every public API element documented
- [ ] Structure mirrors system structure
- [ ] Consistent format across all entries
- [ ] All parameters documented with types
- [ ] Default values stated
- [ ] Return types and values described
- [ ] Errors/exceptions listed
- [ ] Examples for non-obvious usage
- [ ] No tutorial-style instruction
- [ ] No explanatory tangents
- [ ] Warnings for dangerous operations
- [ ] Cross-references where related

## Before/After Example

**Before (mixed with explanation/how-to):**
> ## The Database Class
>
> Databases are essential for storing application data. Our Database class makes it easy to interact with your data layer. Let's see how to use it.
>
> First, you'll want to create an instance:
> ```python
> db = Database(url)
> ```
>
> The URL should include your credentials. This is important for security.

**After (pure reference):**
> ## Database
>
> Client for database operations.
>
> ### Constructor
> ```python
> Database(url: str, pool_size: int = 5, timeout: int = 30)
> ```
>
> ### Parameters
> | Name | Type | Required | Description |
> |------|------|----------|-------------|
> | url | str | Yes | Connection URL including credentials |
> | pool_size | int | No | Maximum concurrent connections. Default: 5 |
> | timeout | int | No | Connection timeout in seconds. Default: 30 |
>
> ### Raises
> - `ConnectionError` — Invalid URL or unreachable server
> - `AuthenticationError` — Invalid credentials in URL
>
> ### Example
> ```python
> db = Database("postgres://user:pass@localhost/mydb")
> ```
>
> See [How to configure database connections](../how-to/database.md) for setup guidance.
> See [Understanding connection pooling](../explanation/pooling.md) for background.
