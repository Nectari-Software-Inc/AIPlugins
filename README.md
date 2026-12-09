# Nectari Analytics plugin marketplace

Nectari Analytics lets you ask Codex or Claude Code questions about your Nectari data. Start with “Which data models can I access?” If you have a sales model, try “Show total sales by month this year.”

Queries are read-only. Your Nectari site checks your account permissions and returns the results to the client where you asked the question. You sign in to Nectari in your browser.

You need the HTTPS application address of a Nectari site with MCP enabled and a Nectari account with read access. The install ID in both clients is `nectari-analytics@nectari`.

## Install from GitHub

### Codex

```sh
codex plugin marketplace add Nectari-Software-Inc/AIPlugins
codex plugin add nectari-analytics@nectari
```

### Claude Code

In Claude Code 2.1.292 or later, you can add the marketplace and install the plugin with one shell command. [Claude Code installation guide](https://code.claude.com/docs/en/plugins/install#add-and-install-from-your-shell)

```sh
claude plugin install nectari-analytics --marketplace Nectari-Software-Inc/AIPlugins
```

If your Claude Code CLI supports plugins but lacks the `--marketplace` install option, run these commands separately.

```sh
claude plugin marketplace add Nectari-Software-Inc/AIPlugins
claude plugin install nectari-analytics@nectari
```

## Connect your site

In Codex Desktop, select **Set up Nectari Analytics** after installation. In the Codex CLI or a new Codex chat, ask **“Connect Nectari Analytics to my site.”** In Claude Code, enter your application address in the **Nectari site URL** field. [Connection and sign-in instructions](plugins/nectari-analytics/README.md)

## Test from the Nectari worktree

Run the commands for your client from the worktree root. If you clone the standalone marketplace repository, use `./` in place of `./.ai-plugins`.

| Client | Register the local marketplace | Install the plugin |
| --- | --- | --- |
| Codex | `codex plugin marketplace add ./.ai-plugins` | `codex plugin add nectari-analytics@nectari` |
| Claude Code | `claude plugin marketplace add ./.ai-plugins` | `claude plugin install nectari-analytics@nectari` |

Verify installation with `codex plugin list --marketplace nectari` or `claude plugin list`. You can test installation before a Nectari site is available.

## Release layout

Publish the **contents of `.ai-plugins/`** at the root of the public repository, including the hidden catalog directories.

| Path in the public repository | Purpose |
| --- | --- |
| `.agents/plugins/marketplace.json` | Registers the `nectari` marketplace and plugin path in Codex. |
| `.claude-plugin/marketplace.json` | Registers the same marketplace name and plugin path in Claude Code. |
| `plugins/nectari-analytics/.codex-plugin/` | Codex registration in `plugin.json` and its onboarding instructions in `skills/setup/SKILL.md`. |
| `plugins/nectari-analytics/.claude-plugin/` | Claude Code registration, site URL prompt and HTTP MCP connection in `plugin.json`. |
| `plugins/nectari-analytics/` | Both clients share the setup guide and artwork. Add future BI workflows once under `skills/<skill-name>/SKILL.md`. The current release queries data through the site's MCP tools. |

Keep the marketplace name, plugin name and package path stable. Update the version in both plugin manifests together and tag the corresponding Git commit. To install a specific release, register the marketplace at the tag first. For example, use `codex plugin marketplace add Nectari-Software-Inc/AIPlugins --ref vX.Y.Z` or `claude plugin marketplace add "Nectari-Software-Inc/AIPlugins#vX.Y.Z"`, replacing `vX.Y.Z` with a published tag. Then install `nectari-analytics@nectari` from that marketplace.

The tagged plugin folder is also the source for future directory submissions. When preparing an OpenAI directory release, a portable root `plugin.json` can be assembled in the submission package from the Codex manifest alongside any required connection declaration. The shared skills and Git install ID can stay in place.

## Publication details

Installation tested with Codex CLI 0.166.0 and Claude Code 2.1.337. The oldest supported Nectari release with MCP is pending confirmation.

Replace the remaining placeholders with the approved public destinations before sharing the repository with customers. Link to the repository from the official Nectari site so customers can verify the publisher.

| Resource | Destination |
| --- | --- |
| Public GitHub repository | [Nectari-Software-Inc/AIPlugins](https://github.com/Nectari-Software-Inc/AIPlugins) |
| Official Nectari plugin page | `NECTARI_PLUGIN_PAGE_URL` |
| Customer support | `NECTARI_SUPPORT_URL` |
| Privacy notice | `NECTARI_PRIVACY_URL` |
| Applicable license or terms of use | `NECTARI_TERMS_URL` |
