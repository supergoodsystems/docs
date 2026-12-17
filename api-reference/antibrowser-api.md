# The Antibrowser

> Start, drive and inspect hosted browsers.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-api

- [Working with the Antibrowser](working-with-antibrowser.md): Give your agents hosted browsers with the Antibrowser, hand them to a person when needed, and keep their identity between sessions.
- [Overview](antibrowser-api-overview.md): Base URL, authentication, errors, IDs, and limits shared by every Antibrowser API endpoint.
- [Sessions](antibrowser-sessions.md): Start a hosted browser, connect to it over CDP, read its state, and stop it.
- [Live links](antibrowser-live-links.md): Let a person watch a session or take over from the agent, without a Supergood login.
- [Files](antibrowser-files.md): Put files into a session for upload forms, and collect the files its browser downloads.
- [Events](antibrowser-events.md): Read a session's audit log: navigations, actions, control changes, files, and lifecycle.
- [Recordings](antibrowser-recordings.md): Get a session's video, line it up with the session's audit log, and download its network traffic as a HAR.
- [Identity management](antibrowser-identities.md): Carry logins and fingerprints between browser sessions: create, reuse, inspect, and purge identities.
- [Antibrowser MCP server](antibrowser-mcp.md): Connect an MCP client so an AI agent can start, drive, inspect, and stop hosted browsers.
- [Data handling and retention](antibrowser-data-handling.md): What a browser session keeps at each retention, what zero retention removes, and what it does not cover.
