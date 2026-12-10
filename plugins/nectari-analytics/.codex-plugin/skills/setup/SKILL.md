---
name: setup
description: Set up or reconnect the user's Nectari MCP server in Codex and verify the connection.
---

# Connect to Nectari

Keep the conversation to the address, browser sign-in, and result. Run the setup steps quietly. Leave command output and technical diagnostics out of the analyst's messages.

1. **Get the site.** Check `codex mcp get nectari`. Reuse the saved HTTP endpoint on reconnect, or use the URL the analyst already supplied. If you need an address, ask only “What’s your Nectari Central Point URL? For example, https://your-central-point.nectari.com”. Keep the HTTPS host, port and application path, trim the trailing slash, and append `/mcp` exactly once. If the analyst supplies localhost, a local IP address, or a dashboard or sign-in link, ask for their HTTPS Central Point base URL instead.
2. **Save the connection.** Reuse a matching entry. If the lookup failed for any reason other than a missing entry, stop before writing. If the name already points elsewhere, show the two destinations and confirm before switching. Register a missing or confirmed replacement entry with `codex mcp add nectari --url <endpoint>`, passing the endpoint as one literal argument. When saving requires permission, use Codex’s built-in approval for this one command. Name the site and the effect in the request, for example “Allow Codex to save <site> as your Nectari connection for future chats?” If approval is denied, stop before sign-in.
3. **Sign in.** For a saved site, try verification first and sign in only when authentication is required. If registration already started Codex’s browser sign-in, continue that flow. If sign-in is required and no flow has started, run `codex mcp login nectari --scopes mcp:read`. Tell the analyst “Continue in your browser to sign in to Nectari and approve read access.” If the browser does not open and Codex supplies a sign-in link, offer that link while the same login is pending. Credentials and consent belong in the browser.
4. **Verify before confirming.** Call `nectari_list_environments` through the saved `nectari` connection using the analyst’s normal Codex settings. Use the tool only if the session has loaded the intended site, especially after a switch. A successful call is the confirmation. For example, if it returns Production, say “You’re connected to Nectari with read access to **Production**.” For an empty result, say “You’re connected to Nectari. No environments are visible to your account.” A saved URL or a completed browser login alone leaves verification pending.

## When a step fails

Stop at the failed step. Give the observed problem in plain language and **one** next action. Keep server registration inside setup. Never hand the analyst a command, direct them to MCP settings, or suggest changing permissions to finish a blocked registration. If the analyst declines approval, respect that choice and simply confirm that setup stopped.

| What happened | What to tell the analyst |
| --- | --- |
| Codex policy denied permission to save this site | “Codex blocked this chat from saving your Nectari connection, so sign-in couldn’t start. Please share this message with Nectari support.” |
| Saving failed for another reason | State the reported reason briefly and ask the analyst to share the message with Nectari support. |
| The endpoint returned a missing page or a regular website | “I couldn’t find the Nectari MCP service at that address. Please confirm with Nectari support that MCP is enabled for your Central Point.” |
| Codex reported a certificate error | “Setup is incomplete because Codex couldn’t verify the site’s certificate. Please share your Central Point address with Nectari support.” |
| The intended tool is unavailable in this chat after setup or a site switch | “Your connection is saved. Open a new Codex chat and ask ‘Which Nectari environments can I access?’ to verify it.” |

For a canceled sign-in, let the analyst resume setup when ready. For other errors, choose one action appropriate to the observed failure. Never change, bypass, or ask the analyst to change certificate or trust settings, even temporarily to verify. Avoid alternate OAuth clients, helper scripts, or repeated login attempts to work around a failure.