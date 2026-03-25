# Workflow: Reflect and Learn

## Purpose
Capture insights from debugging sessions, back-and-forth with users, or trial-and-error problem solving to create self-learned rules that help avoid the same mistakes in future tasks.

## Trigger Conditions
- Multiple attempts to solve a problem, with some failing
- Back-and-forth discussion to debug an issue
- Learning something new about the codebase or tools
- Identifying patterns that could be codified as rules

## Steps

### Step 1: Identify the Problem Pattern
- Note the original issue/error
- Document the failed attempts and what was tried
- Identify the root cause

### Step 2: Create or Update a Self-Learned Rule
- **Location**: Save to `.airules/` folder (NOT `.airules/workflows/`)
- **Naming**: Use format `sl-XX-description` where:
  - `sl` = "self learned"
  - `XX` = incrementing number (01, 02, 03, etc.)
  - `description` = dash-separated topic (e.g., `mermaid-error-prevention`)
- **Examples**:
  - `sl-01-mermaid-error-prevention`
  - `sl-02-avoid-escape-issues`
  - `sl-03-special-character-handling`

### Step 3: Rule Content Template
```markdown
# [Rule Title]

## Summary
[What problem this rule solves]

## Key Learnings

### What NOT to do:
- [Pattern that causes errors]

### What TO do:
- [Simplest working solution]

## Example
[Before/After code showing the fix]
```

### Step 4: Update Existing Self-Learned Rules
- It's okay to **update existing self-learned rules** (files starting with `sl-`) if that's the best choice
- This allows rules to evolve and become more accurate over time
- Only update rules that begin with `sl-`
- For rules not yet in `.airules/`, create new ones following the naming pattern above

## Key Principles

### Rule Placement
- Self-learned rules go in `.airules/` folder
- Workflow files go in `.airules/workflows/` folder
- Don't confuse the two locations

### Rule Naming
- Use `sl-XX-description` for self-learned rules
- Use `XX-description` for workflow files
- Keep descriptions concise and descriptive

### Rule Evolution
- Rules can and should be updated as understanding improves
- Updates to existing `sl-*` files are encouraged when needed
- Focus on accuracy and clarity over keeping outdated information