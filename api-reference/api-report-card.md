# API Report Card

> Search for a vendor's official API, check supported operations and MCP availability, and request research without an API key.

Does a vendor's API already support the read or write you need? Use the public [API Report Card](https://supergood.ai/api-report-card) to check before building an integration. You can skip this step when requesting Supergood access.

## Check coverage through MCP

Add `https://mcp.supergood.ai/mcp` to your [MCP client](mcp-server.md#public-api-report-card) without credentials. Call `check_api_coverage` with `{"platform":"ClickUp"}`. No account, approval or signup is required. The tool checks Supergood’s public directory without contacting the vendor.

Send only the public product name. Respect limits on sharing. If you inferred the name, ask before sending it. For `clarify`, confirm the product with the user, then repeat the original lookup with the selected `candidate_id`. For `found`, open `api_url` for the JSON card. See [all result statuses](mcp-server.md#report-card-results).

## Search for a platform and read its API Report Card

The API Report Card uses `https://supergood.ai/api/v1` without an `Authorization` header. Send only a public product name or domain. Keep credentials, private URLs and customer data out of requests.

1. **GET** `https://supergood.ai/api/v1/platforms/search` with `q` set to a public product name or domain. Check the matches in `results` and choose the correct `id`. Ask the user if the match is ambiguous.
2. **GET** `https://supergood.ai/api/v1/platforms/{id}` with that ID. For example, searching for ClickUp returns the ID `clickup`.

```bash
curl -fsS "https://supergood.ai/api/v1/platforms/search?q=ClickUp"
curl -fsS "https://supergood.ai/api/v1/platforms/clickup"
```

Try it in your browser. [Search for ClickUp](https://supergood.ai/api/v1/platforms/search?q=ClickUp) or [open its JSON card](https://supergood.ai/api/v1/platforms/clickup).

Read `grade`, `tier` and `verdict` for access restrictions. Check `operations.can` and `operations.cannot` for the specific action, `mcp` for the vendor's MCP support and `last_verified` for freshness.

Check `mcp_assessed` on search results and `mcp.assessed` on the full card. When false, vendor MCP support is unknown even if the v1 rating reads `NONE`. Before reporting a negative finding, check `mcp.last_verified`. The top-level date is for the whole card. The MCP tool returns `vendor_mcp: null` for an undated `NONE`.

The separate `integration_options.get_started.mcp` object describes Supergood’s server. Its `public_tools` are available without an account. The vendor’s grade does not establish that Supergood has an integration.

A search with `status: "unknown"` means no assessment matched. If `operations.listed` is false or the action is absent, coverage is unknown. Check the vendor’s documentation before deciding.

## Read this guide through MCP

After signing in to a [Supergood MCP server](mcp-server.md), use `search_docs` with `{"query":"API Report Card"}` or call `get_docs_page` with `{"slug":"api-report-card"}` for these calls and examples.

## Request research, correct a card or send feedback

Send these requests to `https://supergood.ai` without an `Authorization` header. Before an agent sends a POST, show the user the exact JSON and get their permission. Use `Content-Type: application/json` and leave out credentials and customer data.

| Call | When to use it |
| --- | --- |
| `POST /api/v1/platform-requests` | For a missing platform, send `request_type: "missing_platform"`, `platform_name` and the search's `search_id` as `from_search`. To record a missing operation, send `request_type: "missing_operation"`, the platform ID as `platform` and the action as `operation`. |
| `POST /api/v1/platform-corrections` | Send the platform ID as `platform`, a `correction` and any public `evidence_urls`. |
| `GET /api/v1/requests/{receipt}` | Check a request or correction using its receipt. Keep the receipt private because it grants access to the submission. |
| `POST /api/v1/feedback` | Set `about` to `search`, `platform` or `api` and include `helpful` or `comment`. Include the ID as `platform` for feedback on a card. |

Reporting a missing operation records demand only. To apply for a new workspace, use [`request_supergood_access`](mcp-server.md#request-access-through-mcp) or the [signup guide](../auth.md). Submit through one channel only, after explicit consent.

If a call returns HTTP 429, wait for the number of seconds in `Retry-After`. For complete payloads and responses, see the [REST reference](https://supergood.ai/api-report-card/api), [Markdown guide](https://supergood.ai/api-report-card/api.md) and [OpenAPI document](https://supergood.ai/api/v1/openapi.json).
