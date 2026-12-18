---
name: setup
description: Connect Nectari Analytics, check access, switch Central Points or sign in again when access expires, tools are missing or sign-in is blocked.
---

# Connect to Nectari

Use this chat’s connection controls. For how-to questions, explain without taking action.

## Connect and verify

1. **Reuse the intended connection.** Check access first unless the analyst requests sign-in or Nectari requires it. Skip setup if access works.
2. **For a new site or confirmed switch**, use the HTTPS Central Point URL. Ask only if missing. Preserve the host, port and application path. Trim trailing slashes and append `/mcp` only if missing. Register `nectari` using Streamable HTTP.
3. **Sign in once** when required or requested. Continue any sign-in started during setup. Ask the analyst to review read access (`mcp:read`) in the official sign-in flow.
4. **Verify access** after setup or sign-in. For each check, call `nectari_list_environments` without arguments. Report the names on success. An empty list confirms connection with no visible environments. Resume the original request when possible.

## If access fails

- Report network, certificate or permission errors and stop, even if sign-in appears necessary.
- Missing tools or unknown status alone cannot establish expiry. Refresh tools once if possible. If still uncertain, ask before setup or sign-in unless already requested.
- If only this chat is blocked from starting sign-in, explain why and suggest a permitted sign-in option. If none exists, refer the analyst to their workspace administrator.
- If verification fails after sign-in, report that access remains unconfirmed. Do not restart sign-in.

## Safety

- Ask for a clean site URL if given a local address, sign-in or dashboard link, embedded credentials, query or fragment.
- Show both sites and confirm before switching. Verify the new site and application path before any Nectari call. Stop if uncertain.
- Never request credentials, tokens, codes or callback URLs. Never expose secrets or use signed-in browser tabs to access data.
- Stop if the analyst cancels or declines. Never bypass policy or security checks, reset a saved connection or retry a blocked action.
