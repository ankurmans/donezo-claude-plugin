# Donezo Inbox for Claude

Donezo Inbox is an email client for Gmail, Google Workspace, Outlook and Microsoft 365. This plugin connects Claude to the inboxes you have added to it and gives Claude seven skills for working through them.

## What it does

- Tells you what needs a reply, and who has not answered you, across every inbox at once.
- Finds an email or an attachment and answers your question from it.
- Drafts replies in the right thread, sends or schedules them when you ask, and brings a conversation back if nobody answers.
- Clears newsletters and unsubscribes from the ones you pick.
- Briefs you before meetings with what you last said to each guest, and finds times to offer.
- Gives an AI agent its own email address, separate from yours.

Try "What needs a reply from me?", "Find the email about the lease and draft an answer" or "Brief me on tomorrow's meetings".

## Signing in

You need a Donezo Inbox account, which you can create on the Donezo Inbox website by signing in with Google or Microsoft. The first time Claude uses the plugin, your browser opens Donezo Inbox. You sign in there and choose what Claude may do:

| Choice | Read and search | Save drafts | Archive, snooze, label, unsubscribe | Send, schedule, move to trash, change rules, share |
| --- | --- | --- | --- | --- |
| Read only | yes | no | no | no |
| Drafts only | yes | yes | no | waits for your approval |
| Read and write, with approval | yes | yes | yes | waits for your approval |
| Read and write | yes | yes | yes | yes |

Requests that wait are in Donezo Inbox, in the Approvals list under Developer. To change the choice or disconnect, open Connected apps under AI Agents.

Say "Help me get started with Donezo Inbox" to begin.

## What it runs and connects to

The plugin is seven sets of written instructions and a connection to one remote server: Donezo Inbox's own, run by KMF Ventures. It runs no code on your computer.

Claude sends that server what a request needs: a search, the conversation to open, the text of a draft or the time to send it. The server reads your mail from Google or Microsoft at that moment and returns it to Claude.

## What the tools can change

- **Send:** emails, scheduled emails and calendar invitations go to other people. An unsubscribe request goes to the sender of the newsletter.
- **Organize:** archive, snooze, label, star, mark as read, and set reminders and follow-ups.
- **Move to trash:** emails and drafts can be moved to trash, where you can still get them back. No tool empties the trash.
- **Delete:** inbox rules, saved snippets, cancelled scheduled emails and your own team comments are deleted for good.
- **Share:** with a team plan, a conversation or a comment can be shared with your teammates.
- **Create:** calendar events, inbox rules, snippets and agent inboxes.

Some of these need a paid plan, and the tool says so when one does. Claude can read Google and Outlook calendars you have connected, and can create events in Google Calendar only.

## Where AI is used

Claude writes the drafts and answers. The Donezo Inbox server does not pass your request to another AI model.

One feature of Donezo Inbox itself does use AI. If you turn on its inbox assistant, it sorts new mail, applies the inbox rules you add (including rules you add through this plugin) and can write reply drafts. For that, Donezo Inbox sends the text of the email to Claude, run by Anthropic, or to an open model run by Groq when Claude is unavailable. If you have set up an AI provider of your own in Donezo Inbox, it goes there.

## Data and privacy

- Donezo Inbox does not keep a copy of your Gmail or Outlook mailbox. It hosts agent inboxes, so it stores the mail in those until you delete it.
- An email you schedule is stored with its text and recipients, and that record stays after it is sent, until you delete your data. A request that waits for approval is stored until you decide, or for 24 hours.
- Each call is listed in an activity log that you can read, kept for 90 days.
- Conversations with people on your never-send-to-AI list are left out of every result.

The rest is in Donezo Inbox's privacy policy, which this listing links to.

## Help

The tool reference, support page and terms are linked from this listing and from the Donezo Inbox website.
