---
slug: /mcp-server
sidebar_position: 9
---

# MCP Server

CubeAPM provides an MCP (Model Context Protocol) server that lets AI assistants query logs, metrics and traces in CubeAPM, so they can help you analyze your application's performance through natural language questions.

The MCP server is served at `/api/mcp` on the same address as the CubeAPM UI. For example, if you open CubeAPM at `https://cube.yourdomain.com`, the MCP server URL is:

```
https://cube.yourdomain.com/api/mcp
```

Every request must carry a credential, and the assistant can never do more than the user it acts for. There are two ways to connect:

- **Sign in with OAuth** (recommended): the assistant opens your browser, you log in to CubeAPM and approve what it may read. Nothing needs to be copied. Use this if your MCP client supports OAuth, as Claude Code, Cursor and Claude Desktop do.
- **API token**: create a token in CubeAPM and add it to the client's configuration as a header. Use this for clients without OAuth support, and for scripts.

## Connect with OAuth

Add CubeAPM to your client with just the URL, and no `Authorization` header.

### Claude Code

```shell
claude mcp add --transport http cubeapm https://cube.yourdomain.com/api/mcp
```

Then run `/mcp` in Claude Code, select **cubeapm** and choose **Authenticate**.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "cubeapm": {
      "url": "https://cube.yourdomain.com/api/mcp"
    }
  }
}
```

Then choose **Connect** next to the server in Cursor's MCP settings.

### Approving access

Your browser opens a CubeAPM page (log in first if needed) that names the assistant and asks what it may do:

- **Accounts**: for each account, the most the assistant may do there, up to your own role. Accounts left at **No access** are kept out of its reach.
- **Scopes**: which kinds of data it may read: logs, metrics and traces.

Choose **Approve** and the assistant connects, or **Deny** to refuse.

Approved assistants are listed as connected apps in **Settings > API Tokens**, where you can disconnect them at any time.

## Connect with an API token

### Create a token

1. Open **Settings > API Tokens** in CubeAPM UI, and choose **Create token**.
1. Give the token a name, and choose:
   - for each account, the most the token may do there, up to your own role
   - the scopes it may use: read logs, read metrics, read traces
   - when it expires: in 30 days, 90 days, 1 year, or never
1. Copy the token. It starts with `cube_pat_` and is shown only once.

A token never does more than you can. It is checked against your current role on every use: if your role in an account is lowered, or you are removed from the account, the token's access drops with it.

Revoke a token in **Settings > API Tokens** when it is no longer needed.

### Add it to your client

Send the token in an `Authorization: Bearer` header.

#### Claude Code

```shell
claude mcp add --transport http cubeapm https://cube.yourdomain.com/api/mcp \
  --header "Authorization: Bearer <your_token>"
```

#### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "cubeapm": {
      "url": "https://cube.yourdomain.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <your_token>"
      }
    }
  }
}
```

#### Other clients

Most clients take a configuration like this:

```json
{
  "mcpServers": {
    "cubeapm": {
      "type": "http",
      "url": "https://cube.yourdomain.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <your_token>"
      }
    }
  }
}
```

### Bot tokens

Sys admins can also create bot tokens in **Admin > API Tokens**, for automation that should not depend on any one user. A bot token starts with `cube_bot_` and belongs to no user: it keeps the accounts and roles it was given until it is revoked or expires.

The same page lists every token and connected app on the installation, and sys admins can revoke any of them.

## Multiple accounts

If you can read more than one account, the assistant finds them with the `list_accounts` tool and passes the one to read as `account_id` to the other tools. You usually don't need to do anything: ask about an account by name and the assistant picks it.

To make one account the default, add an `X-Cube-Account-Id` header with the account's id to the client's configuration. The assistant can still read your other accounts by passing `account_id`.

## Available Tools

The MCP server provides the following tools. A tool is available only if the token or approval includes its scope: other tools are not shown to the assistant, and are refused if called.

### Accounts Tools

| Tool            | Description                                                |
| --------------- | ---------------------------------------------------------- |
| `list_accounts` | List the accounts you can read, with your role in each one |

### Logs Tools

Scope: read logs (`logs:read`)

| Tool                          | Description                                              |
| ----------------------------- | -------------------------------------------------------- |
| `discover_logs_stream_fields` | Discover available log fields and their values           |
| `query_logs`                  | Query log entries with filtering and search capabilities |
| `get_log_hits`                | Get log volume over time (time series data)              |

### Metrics Tools

Scope: read metrics (`metrics:read`)

| Tool                    | Description                                                          |
| ----------------------- | -------------------------------------------------------------------- |
| `discover_metrics`      | List all available metrics in the system                             |
| `discover_label_values` | Get unique values for specific labels (services, environments, etc.) |
| `query_metrics_range`   | Query metrics over a time range (returns time series data)           |
| `query_metrics_instant` | Query metrics at a specific point in time                            |

### Traces Tools

Scope: read traces (`traces:read`)

| Tool                            | Description                                     |
| ------------------------------- | ----------------------------------------------- |
| `discover_traces_stream_fields` | Discover available trace streams                |
| `query_traces`                  | Query trace entries with filtering capabilities |
| `get_trace_hits`                | Get trace volume over time (time series data)   |

## Usage Examples

Once connected, you can ask the AI assistant natural language questions about your telemetry data. The AI will automatically use the appropriate MCP tools to fetch the data from CubeAPM.

### Example Queries

You can ask questions like:

- **Show me the last 10 logs for the order service**
- **What is the RPM (requests per minute) of the order service?**
- **What database queries are being used by the order service?**
- **How many errors are there in the order service due to database issues?**
- **Show me traces for the payment service from the last hour**
- **What is the p95 latency for the API gateway?**
- **List all services that have errors in the last 24 hours**

### How It Works

The AI assistant will automatically:

1. **Discover metadata** - Use discovery tools to find available services, environments, and other metadata
1. **Construct queries** - Build appropriate queries using the MCP tools based on your question
1. **Retrieve data** - Fetch the relevant data from CubeAPM
1. **Present results** - Format and present the data in a readable format

## MCP on the private port (deprecated)

Earlier versions served MCP at `http://<ip_address_of_cubeapm_server>:3140/mcp`, on the private port. It is still served there, but it is deprecated and will be removed in the next release. Move your clients to `/api/mcp`.

:::warning
MCP on the private port has no authentication: anyone who can reach the port can read every account. It reads the account named by an `X-Cube-Account-Id` header, or else account 1.
:::

To stop serving it now, set:

```properties
mcp.private-port.disable=true
```
