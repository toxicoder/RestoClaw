# Workflow: Mermaid Syntax Error Resolution

## Purpose
Capture insights from Mermaid flowchart parsing errors to avoid repeated debugging cycles when fixing syntax issues with special characters in node labels and styles.

## Trigger Conditions
- Mermaid parse error with cryptic token expectations (e.g., "got 'PS'", "Expecting 'SQE'")
- Error points to node label containing parentheses, backslashes, or special characters
- Multiple attempted fixes (escaping, quoting, angle brackets) all fail

## Steps

### Step 1: Extract the Error Pattern
- Note the exact error message and line number
- Identify the problematic node label (e.g., `ReplyDraft[reply-draft \(future\)]`)
- Identify the type of special character (parentheses, backslashes, quotes)

### Step 2: Root Cause Analysis
- In Mermaid flowcharts, square brackets `[label]` are sensitive to special characters
- Parentheses inside square brackets cause parse errors, even when escaped
- Backslash escaping (`\(` and `\)`) does not work in node labels
- Angle brackets `<label>` may also fail in some contexts

### Step 3: Apply Simplest Fix
- Remove parentheses entirely rather than trying to escape them
- Use plain text: `ReplyDraft[reply-draft future]` instead of `ReplyDraft[reply-draft (future)]`
- For color contrast, add `color:#000` to subgraph styles

### Step 4: Verify Fix
- Confirm the node label syntax is now valid
- Ensure subgraph labels have readable text (dark on light backgrounds)

## Key Learnings

### What NOT to do:
- Don't use backslash escaping: `\[` and `\]` cause parse errors
- Don't use quotes inside square brackets: `["label"]` may still cause issues
- Don't assume angle brackets will work: `<label>` may also fail

### What TO do:
- Remove special characters and simplify the label text
- Use plain text with hyphens/spaces: `reply-draft future`
- Add `color:#000` to subgraph styles for readability

### Parse Error Clues:
- "got 'PS'" after `\(future\)` indicates parser confused by backslash-escaped parentheses
- Parser expects tokens like `SQE`, `DOUBLECIRCLEEND`, `PE`, etc., but gets unexpected input

### Updating Existing Self-Learned Rules:
- It's okay to **update existing self-learned rules** (files starting with `sl-`) if that's the best choice
- This allows rules to evolve and become more accurate over time
- Only update rules that begin with `sl-`
- For rules not yet in `.airules/`, create new ones following the naming pattern above

## Example

**Original (fails):**
```mermaid
ReplyDraft[reply-draft \(future\)]
```

**Error:**
```
Parse error on line 25:
...yDraft[reply-draft \(future\)]    end
-----------------------^
Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', ..., got 'PS'
```

**Fix:**
```mermaid
ReplyDraft[reply-draft future]
```

**Color fix for subgraph labels:**
```mermaid
style External fill:#e1f5ff,stroke:#333,color:#000
style ChannelAdapters fill:#fff3e0,stroke:#333,color:#000