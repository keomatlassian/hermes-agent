# Atlassian Rovo for Hermes

Search Jira, read Confluence pages and update work through Atlassian's
hosted [Rovo MCP server](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/).
The portable package includes the `rovo` server and one skill,
`atlassian-rovo:jira-confluence`.

## Install and sign in

Use Hermes 1.0.6 or later with MCP support and an Atlassian Cloud account
with access to the sites you want to use. Your organization must allow the
connection. Check for an existing `mcp_servers.rovo` in the active profile
first. A server with that name in your configuration takes precedence.

Once the plugin is listed in the Hermes catalog, run these commands in the
same profile:

```sh
hermes plugins install atlassian-rovo --enable
hermes mcp login rovo
```

For a local checkout, replace the install command with
`hermes plugins install "file://$PWD" --enable` from the repository root.

Review the requested permissions and site access in your browser. Return
to the terminal and wait for Hermes to report **Authenticated**. Start a
new chat and try:

> Use Rovo to list just the names of my accessible Atlassian sites. Make no changes.

Approve the read once. Check for the expected site in the result.
`hermes mcp list`, `get` and `test` can omit plugin servers. A list of
tools alone does not verify access to your site.

Try a more specific task with your own issue key and site:

> Read ABC-123 on example.atlassian.net and compare its acceptance criteria
> with the linked Confluence spec. Link to the source for each difference.
> Draft a comment here without posting it.

## How OAuth works

Hermes handles the OAuth browser flow, PKCE, token storage and refresh.
The Streamable HTTP endpoint challenges unauthenticated requests and
advertises its authorization server. Hermes can identify itself with its
client metadata URL or register a public client dynamically. You do not
need to create an OAuth app or put an API token in the plugin.

Portable Agent Plugins v1 accepts a URL without credentials. Adding an
`auth` field to `mcp.json` causes Hermes to skip the server. Explicit
`hermes mcp login rovo` starts sign-in and Hermes reuses the saved grant
for that server and URL. Installation alone does not open a browser.

If the browser rejects the client metadata URL before redirecting, use
this entry under `mcp_servers` in the active profile's `config.yaml` to
select dynamic registration. Merge it with existing settings and rerun
`hermes mcp login rovo`. Check with your administrator if access is denied.

```yaml
mcp_servers:
  rovo:
    url: https://mcp.atlassian.com/v2/mcp
    auth: oauth
    oauth:
      cimd: false
    trust: untrusted
```

## Data and permissions

- Hermes sends tool arguments, such as search terms, issue keys and page
  edits, to `https://mcp.atlassian.com/v2/mcp` over HTTPS. Atlassian handles
  sign-in through its authorization service at `auth.atlassian.com`. Hermes
  listens temporarily on a local loopback port for the browser callback.
- Results can include private workspace content. They enter the Hermes
  conversation and can reach your configured model provider. Only request
  content you are allowed to share.
- The hosted [tool set](https://support.atlassian.com/atlassian-ai-gateway/docs/supported-tools)
  can change independently of this package. The OAuth request may cover
  products beyond Jira and Confluence. Depending on your grant, permissions
  and admin policies, tools can create, edit or delete data, post comments
  and change issue status. Some operations consume Rovo credits.
- The package requests `trust: untrusted`. With normal approvals enabled,
  Hermes asks before each tool call, including reads. Choose **Once** for
  changes. Session or permanent approval applies to the tool with other
  arguments too, including other operations exposed by `executeWrite`.
  Disabling approvals removes this protection.
- Hermes stores OAuth state under `$HERMES_HOME/mcp-tokens/` in the active
  profile. The plugin itself reads no local files outside its package,
  runs no shell commands or background services and adds no telemetry.
  It has no Python or Node dependencies.

## Disconnect

Run `hermes mcp logout rovo` to clear the local login, then
`hermes plugins remove atlassian-rovo`. Remove any manual `rovo` configuration
you added. To revoke the grant at Atlassian, remove the connection in
your Atlassian account's connected apps.

## Validate a checkout

Run `hermes plugins validate . --install-deps` from the repository root.
Verify that the report includes the `rovo` server and no skipped components.
Then follow the local install, login and read-only lookup above.
