---

name: commit-message

description: Use when writing or suggesting a git commit message, or before committing changes.

---



Write a commit message for the current changes.



Steps:

1. Run git diff (or git diff --staged) and read what actually changed.

2. Write a summary line in the imperative mood, at most 50 characters.

   Start with a verb: Add, Fix, Update, Remove, Refactor.

3. If the change needs explaining, add a blank line and 1-3 short bullet points

   saying WHY, not just what.

4. Never use vague words like "test", "update", "changes" or "stuff" alone.

5. Start the summary line with a type prefix: feat:, fix:, style:, docs: or chore:


Example:

Fix nav text contrast for WCAG AA



 - Darken header background to #b51661

 - White nav text now 6.46:1



Show the message first. Do not commit unless the user says so.

