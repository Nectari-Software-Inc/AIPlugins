# Nectari Analytics

After installing `nectari-analytics@nectari`, have your Nectari Central Point URL ready, for example `https://your-central-point.nectari.com`. Localhost and local IP addresses are unsupported for this setup. Use the HTTPS application address, including any port and application path, and omit the dashboard or sign-in page. The plugin adds `/mcp`. Enter credentials and approve access on Nectari's sign-in page in your browser.

## Claude Code

1. Enter your address in **Nectari site URL** and omit the final slash. If you installed from the shell or want to change sites, open a Claude Code session and run `/plugin configure nectari-analytics@nectari`.
2. Open `/mcp`, select the plugin's Nectari server, and choose the authentication action. Complete sign-in in your browser.
3. Return to the chat and try the connection check below. Claude Code saves the site URL. If your session expires, use the same `/mcp` action to sign in again.

## Codex

1. In Codex Desktop, select **Set up Nectari Analytics** on the post-install screen. If you closed it or installed from the CLI, open a new Codex chat and ask **“Connect Nectari Analytics to my site.”**
2. Paste your Central Point address or its full MCP URL when asked. Complete sign-in and consent in your browser. Setup checks which environments your account can access.
3. Codex saves the connection under the user-level server name `nectari`. To reconnect or switch sites, ask the same setup question. Setup reuses your saved site and asks for confirmation before replacing it with a different one.

### Reconnect a saved site

Ask **“Reconnect Nectari Analytics.”** If Codex reports an unknown sign-in status, it couldn't verify access. You can keep the saved address.

If Codex blocks the chat from starting sign-in, open **Settings → MCP servers → nectari** and select **Authenticate** if available. If the button is missing and your organization allows manual sign-in, use the Codex CLI in a terminal under the same user and Codex profile as the app.

1. Run `codex mcp get nectari` and confirm the saved URL matches your site.
2. Run `codex mcp login nectari --scopes mcp:read` and keep the terminal open while you approve read access in your browser.
3. [Check the connection](#check-the-connection) in Codex.

If sign-in is restricted or neither option is available, share the site address, time of failure and a short error description with support. Omit sign-in links and credentials.

### Manual setup in PowerShell

Use this if you prefer to register the connection yourself. It shows the existing configuration if the name `nectari` is already in use.

```powershell
$servers = codex mcp list --json | ConvertFrom-Json -ErrorAction Stop
if ($LASTEXITCODE -ne 0) { throw 'Could not read the saved Codex connections.' }
if ('nectari' -in $servers.name) {
    codex mcp get nectari
} else {
    $nectariSite = Read-Host 'Nectari Central Point URL (for example https://your-central-point.nectari.com)'
    $nectariEndpoint = $nectariSite.Trim().TrimEnd('/')
    if (-not $nectariEndpoint.EndsWith('/mcp', [StringComparison]::Ordinal)) {
        $nectariEndpoint += '/mcp'
    }
    codex mcp add nectari --url $nectariEndpoint
}
```

Complete browser sign-in when prompted. If no prompt appears, [reconnect the saved site](#reconnect-a-saved-site). If the address belongs to another site, use the guided setup to switch.

### Disconnect from Codex

The `nectari` connection is stored separately and survives plugin removal. To disconnect this Codex user from Nectari, sign out and remove the saved server.

```sh
codex mcp logout nectari
codex mcp remove nectari
```

## Check the connection

In either client, ask **“Use Nectari to list the environments I can access.”** A successful response lists the environments visible to your account, which can be empty. If the connection fails, check that the application path is correct, the site has MCP enabled and browser sign-in completed. Open a new session if the tools have not appeared yet.
