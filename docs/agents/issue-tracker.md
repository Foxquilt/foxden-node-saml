# Issue tracker: Jira (NCP)

Issues and specs for this repo live in Jira project **`NCP`** at `https://foxquilt.atlassian.net`. The whole Foxden workspace shares this one project; GitHub Issues is not used.

For any Jira bookkeeping (creating a ticket, sprint assignment, status transitions, linking a PR) invoke the **`jira-housekeeping`** skill. It holds the field ids, transition ids and sprint lookup. Use the Atlassian MCP tools directly only for plain reads and comments.

## Conventions

- **Create an issue**: via `jira-housekeeping`. Type is `Bug` if something is broken, `Story` otherwise, never `Task`.
- **Read an issue**: Atlassian MCP `getJiraIssue` with the key (e.g. `NCP-1234`); comments via `listJiraIssueComments`.
- **List issues**: Atlassian MCP `searchJiraIssuesUsingJql`, e.g. `project = NCP AND labels = "needs-triage" AND statusCategory != Done`.
- **Make an issue a child of a parent**: set the parent via `jira-housekeeping`; otherwise put `Part of NCP-<parent>` at the top of the child's description.
- **Comment on an issue**: Atlassian MCP `addOrEditJiraIssueComment`.
- **Apply / remove labels**: Atlassian MCP `editJiraIssue` on the `labels` field. Jira labels are created on first use.
- **Close**: transition via `jira-housekeeping`. A merged PR moves the ticket to **Dev QA**, not Done; Done comes only after stage verification.

PR titles start with the ticket key: `NCP-1234: <what changed>`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

## When a skill says "publish to the issue tracker"

Create an NCP ticket via `jira-housekeeping`.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single NCP ticket with **child** tickets.

- **Map**: an NCP ticket labelled `wayfinder-map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: an NCP ticket whose parent is the map (or `Part of NCP-<map>` at the top of its description). Labels: `wayfinder-<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, assign it to the driving dev.
- **Blocking**: a Jira "Blocks" issue link. A ticket is unblocked when every blocker is in the Done status category.
- **Frontier query**: JQL for the map's open children, dropping any with an unresolved blocker or an assignee; first in map order wins.
- **Claim**: assign the ticket to yourself, the session's first write.
- **Resolve**: comment with the answer, transition via `jira-housekeeping`, then append a context pointer (gist + link) to the map's Decisions-so-far.
