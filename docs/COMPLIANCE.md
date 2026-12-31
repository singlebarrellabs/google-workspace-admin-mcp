# Compliance posture

Google is tightening how AI agents reach Workspace data. The relevant facts,
checked 2026-12-31 against [Google's usage tiers][tiers], the
[Workspace AI Tools Addendum][addendum] (last modified 2026-12-21), and the
[Google Workspace MCP server list][servers]:

- **The APIs here are Workspace APIs.** The Admin SDK is a Google Workspace API,
  so the Addendum's rule that an AI-agent access tool must use a Google MCP
  applies to this server's use, not just Gmail and Drive. The rule takes effect
  2027-02-01 and does not apply to a tool certified by a Workspace administrator
  under the internal-use exception.
- **Google ships no MCP server for the admin plane.** The generally available
  Google Workspace MCP servers are Gmail, Drive, Docs, Sheets, Slides, Calendar,
  Chat, Tasks, and People API; Developer Preview adds Classroom and Universal
  Search. Directory, Reports, Vault, Cloud Search, Data Transfer and Licensing
  have no hosted equivalent, so there is no Google MCP path to switch to.
- **Admin APIs are not in the first tiering wave.** The usage-tier page names
  the Gmail, Calendar and Drive APIs (and their MCP servers) as the starting
  scope, applies REST tiering only to those three APIs "at this time," and
  publishes no quota or billing change for the admin surfaces. Starting
  2027-02-01, the page says external AI agents that call Workspace REST APIs
  directly instead of MCP are limited to Standard Tier quotas.
- **That is the current state, not a promise.** If Google extends tiering to
  admin APIs or publishes an admin MCP server, this server's status changes and
  this section will say so.

If you need a defensible answer for a security review today: this server calls
Admin SDK REST endpoints with a delegated admin OAuth token, holds no
impersonation path, stores no user data, and has no hosted component. That is
the accurate description of its risk surface; it is not a claim of compliance
with the Addendum.

Policy checked 2026-12-31; re-check before the Addendum takes effect
2027-02-01.

[tiers]: https://developers.google.com/workspace/guides/quota-usage-tiers
[addendum]: https://workspace.google.com/terms/ai-tools/
[servers]: https://developers.google.com/workspace/guides/configure-mcp-servers
