---
name: setup
description: Set up or reconnect the user's Nectari MCP server in Codex and verify the connection.
---

# Connect to Nectari

If the user wants to check their current connection and `nectari_list_environments` is available, call it and report the returned environment names. An empty list means the account has no visible environments.

Direct the user to Nectari's sign-in page in their browser for credentials and consent.

1. Check the saved connection with `codex mcp get nectari`. If an HTTP endpoint is saved and the user supplied no new address and did not ask to switch sites, reuse it and continue to sign-in. If reading the configuration fails for a reason other than a missing server, resolve that error before changing it.
2. For a new connection or a site change, use the user's Nectari Central Point URL. When asking for it, say “Enter your Nectari Central Point URL, for example https://your-central-point.nectari.com. Localhost and local IP addresses are unsupported for this setup.” If given localhost, a local IP address, or a dashboard or sign-in link, ask for the Central Point's HTTPS application address. Keep any port and application path. Trim any trailing slash and append `/mcp` once.
3. Reuse a matching endpoint. If the name is already in use for a different connection, show the existing and proposed destinations and confirm the switch before replacing it. To register the endpoint, run `codex mcp add nectari --url <endpoint>`, passing the URL as one literal argument. The same setting is available under Settings → MCP servers.
4. If sign-in is needed, follow the browser prompt or start it with `codex mcp login nectari --scopes mcp:read`.

After sign-in, use `nectari_list_environments` to verify the connection. If the tool is missing, open a fresh client session. If Nectari requests authentication again, use the saved connection to sign in.
