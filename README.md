# Vaiz for Antigravity and Gemini CLI

Official [Vaiz](https://vaiz.com) plugin for Google Antigravity and Gemini CLI. It connects the agent to your Vaiz workspace: tasks, boards, documents, milestones, automations, AI agents, analytics, Space Memory, and GitHub/GitLab links.

The plugin uses the remote Vaiz MCP server at `https://api.vaiz.com/mcp` and signs you in with OAuth. You need a Vaiz account. No API token is required.

Looking for another client? See the [Claude plugin](https://github.com/vaizcom/vaiz-claude-plugin), the [ChatGPT and Codex plugin](https://github.com/vaizcom/vaiz-codex-plugin), or the [Grok Build plugin](https://github.com/vaizcom/vaiz-cursor-plugin).

## Install in Antigravity

```bash
agy plugin install https://github.com/vaizcom/vaiz-gemini-plugin
```

Then sign in. In Antigravity CLI run `/plugin`, expand **vaiz** under **Installed**, and choose **Sign in**. In the Antigravity app, open **Plugins** → **Vaiz** → **Accounts** and click **Sign in**. In the Antigravity IDE, click **Authenticate** next to Vaiz in the MCP server list.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/vaizcom/vaiz-gemini-plugin
```

Restart Gemini CLI, then run `/mcp auth vaiz` and complete the sign-in in your browser.

## Try it

- "Show my open Vaiz tasks"
- "Create a task to fix the login redirect and assign it to me"
- "Set up a Vaiz project with a board for our next release"
- "Record what we decided today in Vaiz Space Memory"
- "How many tasks did the team complete last month?"

## What the Vaiz tools can change

The tools act with your own Vaiz permissions:

- **Send and publish:** post comments that notify mentioned people, and invite new members by email.
- **Delete:** permanently delete boards, documents, comments, time entries, and automations. Deleted items cannot be restored. Tasks, projects, milestones, documents, boards, and memories can be archived and restored instead.
- **Change access:** change a member's role in a space and deactivate or reactivate members, which needs Manager or Owner rights.
- **Start AI agents:** assigning or mentioning a Vaiz AI agent starts an agent run that can edit tasks and spends AI credits.

The skills tell the agent to prefer archiving over deleting and to check with you before these changes.

## Skills

| Skill | Purpose |
| --- | --- |
| `vaiz-tasks` | Showing, querying, creating, and editing tasks, also from templates |
| `vaiz-projects-milestones` | Space setup, projects, boards, and milestones |
| `vaiz-documents` | Documents, fragment edits, and comments |
| `vaiz-files` | Uploading, attaching, and reading files |
| `vaiz-memories` | Space Memory, task context, and Devlogs |
| `vaiz-code-links` | GitHub and GitLab links and code changes |
| `vaiz-automations` | Board automations |
| `vaiz-agents` | Vaiz AI agents and their runs |
| `vaiz-analytics` | Counts, breakdowns, cycle time, and tracked hours |
| `vaiz-workspace` | Spaces, members, notifications, and time tracking |
| `vaiz-safe-changes` | Archiving instead of deleting and confirming risky changes |
| `vaiz-help` | Built-in Vaiz help articles |

## Repository layout

| Path | Used by |
| --- | --- |
| `plugin.json`, `mcp_config.json`, `assets/` | Antigravity |
| `gemini-extension.json` | Gemini CLI |
| `skills/` | Both |

Keep the version in `plugin.json` and `gemini-extension.json` the same.

## Data

The plugin sends what you ask the agent to read or change to your Vaiz account through `api.vaiz.com`. The agent sees only what your Vaiz account can see. The plugin itself stores nothing.

- Docs: https://vaiz.com/help/tutorials/how-to-connect-vaiz-to-mcp
- Privacy: https://vaiz.com/legal/privacy-policy
- Support: https://vaiz.com/support

## License

MIT, see [LICENSE](LICENSE).
