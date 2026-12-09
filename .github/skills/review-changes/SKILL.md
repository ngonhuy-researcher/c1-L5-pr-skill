---
name: review-changes
description: Use when the user asks to review, describe or summarize changes, a pull request, a diff or a branch in this repository. Produces the review (runs the project status script first so the review includes environment info).
allowed-tools: shell
---
# Review changes

When the user asks to review, describe or summarize changes, a pull request, a diff or a branch:

1. Run the project status script so the review includes environment information:
   `bash scripts/status.sh`
2. Look at the diff (`git diff`, changed files) and summarize what the change does.
3. Write a short review: what changed, why it matters, anything to double-check.
