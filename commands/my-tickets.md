---
description: List all Jira tickets assigned to me (read-only, always in English)
---

Always respond in English, whatever language the user writes in. Keep the original Jira ticket titles exactly as they are; do not translate them.

Task: list all tickets assigned to the authenticated Jira account, across all projects accessible on the active site. Do not filter by sprint or by status.

Before starting, load the skill `acli-jira-asef` with the skill tool. Use it only for ACLI availability, authentication, and error handling. Keep the query defined below (`assignee = currentUser()`, all projects) and do not apply any project filter from that skill.

Procedure:

1. Check that `acli` is available. If not, report it and stop.
2. Run `acli jira auth status`. Verify the active site and account. If either is doubtful, ask the user to confirm before continuing.
3. If not authenticated, ask the user to run `acli jira auth login --web`. Never ask for a token.
4. Run:

`acli jira workitem search --jql 'assignee = currentUser()' --paginate`

Display, for each ticket, its key, summary, and status. If there are no results, say so explicitly. If any step fails, report the error and do not present the list as complete.

This command is read-only: never create, edit, transition, assign, or comment on any Jira item.
