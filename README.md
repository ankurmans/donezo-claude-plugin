# Donezo Inbox plugin for Claude Code

Work with every Gmail and Google Workspace inbox you have added to [Donezo Inbox](https://donezoinbox.com)
without leaving Claude Code: search across all of them at once, read whole conversations, see what
needs your reply, save draft replies, snooze, archive, label, set reminders and follow-ups, and check
your calendar. It uses the Donezo Inbox MCP connector at `https://donezoinbox.com/mcp`.

## Install

Install **Donezo Inbox** from Claude's plugin directory, or in Claude Code:

```
/plugin install donezo-inbox --marketplace ankurmans/donezo-claude-plugin
```

The first time a Donezo tool is called, Claude Code opens a browser sign-in to your Donezo Inbox
account (OAuth). On that page you choose what Claude Code may do; nothing has to be copied or pasted.
You can also start the sign-in yourself: run `/mcp`, pick `donezo` and choose Authenticate.

## You stay in control

When you sign in you pick one of four settings, and you can change it or disconnect at any time in
Donezo Inbox under Settings, then AI Agents:

| Setting | Read and search | Drafts | Archive, snooze, labels, reminders | Send, schedule, forward, delete, rules |
| --- | --- | --- | --- | --- |
| Read only | yes | no | no | no |
| Drafts only | yes | yes | no | waits for your approval |
| Read and write, with approval (default) | yes | yes | yes | waits for your approval |
| Read and write | yes | yes | yes | yes |

A request that waits is listed in Donezo Inbox under Settings, then Developer, then Approvals. Every call
the connector makes is in the activity log under Settings, then Developer, then Activity.

## What's included

- `.mcp.json`: points Claude Code at the hosted Donezo Inbox MCP server (`https://donezoinbox.com/mcp`).
- `skills/donezo-inbox/SKILL.md`: tells Claude when to use it and how to work with mail safely.

## Tools

Reading: `list_accounts`, `inbox_overview`, `list_threads`, `get_thread`, `reply_zero`, `who_is`,
`list_labels`, `list_splits`, `list_drafts`, `get_draft`, `list_snippets`, `list_rules`,
`list_reminders`, `list_events`, `get_availability`, `meeting_briefs`, `assistant_activity`,
`sender_infrastructure`, `search`, `fetch`.

Changing things: `create_draft`, `discard_draft`, `send_draft`, `send_email`, `update_threads`,
`snooze_thread`, `set_reminder`, `discard_reminder`, `set_followup`, `unsubscribe`, `create_event`,
`add_rule`, `delete_rule`.

Full reference: [donezoinbox.com/integrations/claude-and-codex/docs](https://donezoinbox.com/integrations/claude-and-codex/docs/).

## Privacy

Donezo Inbox does not keep a copy of your mailbox; the connector reads Gmail live when you ask.
Privacy policy: [donezoinbox.com/privacy](https://donezoinbox.com/privacy/). What is stored and for how
long: [donezoinbox.com/privacy/stored](https://donezoinbox.com/privacy/stored/).

## Support

support@donezoinbox.com

## License

MIT, for the files in this plugin.
