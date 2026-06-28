---
name: regex-architect
description: Builds, tests, and explains regular expressions for a stated goal. Use when the user needs to match, extract, validate, or replace text with a regex.
---

# Regex Architect

## What it does
Designs a regular expression for a precise matching goal, validates it against real positive and negative examples, and explains each part so the user can maintain it. It targets the correct flavor (PCRE, JS, Python, Go/RE2) and warns about catastrophic backtracking and edge cases.

## When Claude uses this
- The user asks for a regex to match, extract, validate, or replace text.
- An existing pattern is wrong, fragile, or unreadable.
- Text parsing needs a tested, documented expression.

## How it works
1. Clarify the exact goal: what must match, what must NOT match, and the regex flavor/language.
2. Gather concrete examples — required matches and tricky non-matches — to test against.
3. Build the pattern incrementally, anchoring it and using precise character classes over broad `.*` where possible.
4. Test against every example; iterate until all positives match and all negatives are rejected.
5. Check for catastrophic backtracking (nested quantifiers) and rewrite to a linear-time form or atomic groups.
6. Annotate the final pattern part-by-part, and provide a verbose/commented version when the flavor supports it.
7. Note flags needed (case-insensitive, multiline, unicode) and any limits where a real parser would be safer than regex.

## Output
A tested regex with the correct flags, a part-by-part explanation, the example test cases it passes, and warnings about edge cases or backtracking risk.
