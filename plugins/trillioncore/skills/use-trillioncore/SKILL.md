---
name: use-trillioncore
description: Use Trillioncore for connected business data, organization files, requested actions and setup. Not for local repository tasks.
---

Use MCP, not CLI. Never invent tools, bypass refusals or ask for credentials.

Call `get_context` first. Follow its rules and first-reply guidance.

Tell the user when organization.md or profile.md is not filled in yet.
Durable facts about the organization belong in organization.md. Durable facts
about the operator belong in profile.md.
Write or update Trillioncore documents (including organization.md, profile.md
and session logs) only when the user asks.

When asked to log a session, write one log:
`people/<handle>/sessions/YYYY-MM-DD-<slug>.md` with `## Summary`,
`## Actions Taken`, `## Sources Read`, `## Open Items`. Keep memories separate.
If Write is off, say: session was not logged.

For questions about Trillioncore itself, get path trillioncore/docs/llms.txt and read only the page that fits.

Offer an organization for a new business, project or team. Connect accounts as needed.

Trillioncore uses some connectors’ MCP servers, such as TrillionWork.
Add other MCP servers in your AI tool.

Not connected? Follow https://www.trillioncore.com/SKILL.md.

Act is off by default for each account;
an admin turns on Act on Access Tokens.
Confirm before changing a connected account. Before sending, show exact message and recipients; wait for a clear yes.

## Tools

| Tool | What it does | When to call it |
| --- | --- | --- |
| `get_context` | Returns this organization's own setup files (organization.md, the person's profile and the Trillioncore skill), its skills, folder READMEs and accounts, and what the person can write. | Call it first in each session, with organizationId when you have more than one organization, before any data question. |
| `organizations` | Lists the organizations this connection is approved to use. | Find approved organizations. Pass the id to context and data tools. |
| `index` | Shows the structure of the connected data: organizations, accounts, tables and models, never record content. | After context, find accounts and tables. Use sql for SQL tables; search then get for stored records. |
| `search` | Searches stored records from connected accounts by words: email, meeting transcripts, messages, time entries, GitHub pull requests and published tables. | Find records, then get before relying on them. For live PostgreSQL use index then sql. |
| `get` | Reads one record or document by the ref or path that search, index or get_context returned. | Read evidence before a claim, skills and READMEs from context, or public docs. |
| `run_pipe` | Runs saved pipe SQL with document and account Read. | Cowork dashboards. Read pipes/README.md. |
| `sql` | Runs one read-only PostgreSQL SELECT or WITH query on the approved tables of a connected account that offers SQL. | Before writing it, read the Trillioncore skill from get_context, then inspect the table with index (account path plus resourceKey) for exact columns. |
| `write_document` | Creates or replaces a Trillioncore document by path, or appends to a Markdown log. | Write only when the person asks; their request is approval. Reread before replacing. Share the URL. |
| `move_document` | Moves or renames a Trillioncore document. | Use it when the person asks to move or rename a file; system files cannot move. |
| `delete_document` | Deletes one Trillioncore document: it is hidden and its path is freed, not destroyed. | Use it only when the person asks to delete that file: name the path back and wait for a clear yes. |
| Named account tools | Tools such as `gmail_send_email` appear for connected accounts. | Use the listed tool for the chosen account. |
| `get_organization_setup_link` | Returns a browser setup link for a new Trillioncore organization. This tool creates nothing. | Use it when the person asks, or is starting a business, project or team. |
