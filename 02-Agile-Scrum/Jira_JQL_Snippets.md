# Jira JQL Snippets
- Current sprint: `sprint in openSprints() AND assignee = currentUser()`
- Blocked items: `status != Done AND issueFunction in linkedIssuesOf('status != Done','is blocked by')`
- Aging work (>10d): `status != Done AND updated <= -10d`
- Ready but not started: `status = "To Do" AND "Definition of Ready" = Met`
