# google-workspace-admin-mcp

Model Context Protocol (MCP) server for the Google Workspace admin plane. It
calls Admin SDK APIs that manage a tenant: Directory, Reports, Vault,
Cloud Search, Data Transfer, licensing, Groups Settings, and calendar
resources. For Gmail, Drive, Calendar, or Meet user content, use the companion
[`google-services-mcp`](https://github.com/singlebarrellabs/google-services-mcp).

Released on npm. [`docs/TOOLS.md`](docs/TOOLS.md) lists every tool;
[`docs/SETUP.md`](docs/SETUP.md) walks from a clean Cloud project to a working
server.

## Requirements

- A Google Workspace tenant and an admin account that can grant admin roles.
- A Google Cloud project with a Desktop-app OAuth client and the consent screen
  set to **Internal**.
- Node.js 24 or newer.
- One credential: the administrator signs in once; the refresh token is stored
  with owner-only permissions ([`docs/SETUP.md`](docs/SETUP.md#the-seven-day-trap)
  covers consent-screen status and token lifetime).

## Install

```bash
export GWS_CLIENT_ID=...        # Desktop-app OAuth client, Internal consent screen
export GWS_CLIENT_SECRET=...
npx --prefer-offline -y google-workspace-admin-mcp@latest auth
```

Authorization prints a URL, waits for the loopback callback, and stores the
refresh token. Then add the server to your client:

```json
{
  "mcpServers": {
    "gwa": {
      "command": "npx",
      "args": ["--prefer-offline", "-y", "google-workspace-admin-mcp@latest"],
      "env": {
        "GWS_CLIENT_ID": "…",
        "GWS_CLIENT_SECRET": "…"
      }
    }
  }
}
```

That block is the shape Claude Desktop and Claude Code use; OpenCode puts the
same command under `mcp.servers` in its config. A client launched from a shell
that already exports the two variables needs no `env` block.

The server starts **read-only**: mutating tools are absent, not merely refused.
Set `GWS_MODE=write` to register them, and `GWS_PASSTHROUGH=on` for the
allowlisted raw-call tools.

Ask the server for `gws_auth_status` first. It reports the signed-in
administrator, granted scopes, token expiry, mode, and the edition it probed,
with the source of that answer. Full walkthrough, environment variables, admin
roles, and editions: [`docs/SETUP.md`](docs/SETUP.md).

## Scope

| Surface | What it covers |
| --- | --- |
| Directory | users, aliases, groups, members, org units, roles, devices, tokens, domains |
| Reports | audit activities, customer and entity usage reports |
| Vault | matters, holds, held accounts, exports, saved queries, operations |
| Cloud Search | query, suggest, sources |
| Data Transfer | transfers for offboarding |
| Enterprise License Manager | assign, revoke, list |
| Groups Settings | group access and moderation settings |
| Calendar Resources | buildings, rooms, features |
| Passthrough | one allowlisted raw call per enabled API, for what curated tools miss |

## Safety model

- **Admin OAuth only.** No service accounts, no key files, no domain-wide
  delegation, no impersonation: there is no `as` parameter anywhere.
  `test/invariants.test.ts` asserts no registered tool schema has an `as`,
  `subject`, or `impersonate` parameter.
- **No user-content APIs.** Gmail, Drive, Docs, Sheets, Slides, the Calendar
  API, Chat, Meet, Keep, Tasks, Forms, YouTube, Classroom, Sites and Apps
  Script are out of scope. Calendar resources (rooms and buildings) are admin
  data and are in scope.
- **Read-only by default.** Mutating tools are absent unless writes are
  enabled.
- **Confirmation on destructive operations** (suspend, delete, revoke,
  transfer, hold removal, export creation): the caller must pass an explicit
  confirm flag that the tool documents.
- **Append-only local audit log** of every tool call: timestamp, tool,
  access, arguments (secrets redacted), outcome, and duration. For a
  successful call, `src/server.ts` writes the log after the tool runs; if that
  write fails, the caller gets an error and the action is not rolled back.
- **Edition-aware errors.** Vault and Cloud Search require Enterprise,
  Enterprise Plus, or Education; Data Transfer is broadly but not universally
  available. Those tools say so instead of surfacing a bare 403.

The audited paths for tasks people use impersonation for are Vault (legal
holds and eDiscovery), Data Transfer (offboarding), and Reports
(investigation). Usage-tier and compliance notes: [`docs/COMPLIANCE.md`](docs/COMPLIANCE.md).

## What to ask it

- "Find `user@example.com`, list their recent logins, OAuth grants, and
  devices." Uses directory and audit tools, read-only.
- "Who changed group membership in the last week?" Uses flattened audit events.
- "Offboard `user@example.com`: revoke app grants, sign out sessions, list
  devices, then suspend." The destructive calls each ask for confirmation; run
  it in write mode.
- "Can this tenant use Vault?" `gws_auth_status` reports the edition it probed
  and the source of that answer.

## Troubleshooting

The troubleshooting table is in
[`docs/SETUP.md`](docs/SETUP.md#troubleshooting): `auth_required`,
`redirect_uri_mismatch`, `invalid_client`, missing API or role, and
`edition_unavailable`. Report bugs at
[the issue tracker](https://github.com/singlebarrellabs/google-workspace-admin-mcp/issues).

## Development

```bash
npm install
npm run check   # typecheck, lint, scope check, tests
```

`npm run docs:scopes` regenerates the scope list in `docs/SETUP.md` from
`ADMIN_SCOPES`; `npm run check` fails when the two disagree.

Specs live in `openspec/specs/`, one per capability; the archived change that
produced them is under `openspec/changes/archive/`. No live Workspace tenant is
needed to contribute. Verification tiers, tenant access levels, redaction rules
for smoke output, and smoke commands are in
[`docs/SMOKE-TESTING.md`](docs/SMOKE-TESTING.md). Smoke never runs in CI, and
the runner refuses when it detects one.

Release mechanics are in [RELEASING.md](RELEASING.md).

## License

Released under the MIT license. See [LICENSE](LICENSE).
