# Stoop: an open-source Slack alternative

> How I built Stoop, an open-source Slack alternative: channels, threads, huddles, shared docs and an assistant Claude can use. Free to self-host, Apache-2.0.

Team chat for teams that like Slack and don't like the bill. Channels, threads, huddles and shared docs, open source, and free to run on your own server.

[Open Stoop](https://stoop.devshipit.com) [Source on GitHub](https://github.com/devag7/Stoop)

- **Role**: Design and development, solo
- **Open source since**: December 2026
- **Status**: Beta, live at [stoop.devshipit.com](https://stoop.devshipit.com)
- **Price**: Hosted is free for now, self-hosted is free
- **Stack**: Next.js 15, tRPC, Drizzle, PostgreSQL 17, Yjs, Cloudflare Workers
- **License**: Apache-2.0

![A Stoop channel with messages, reactions and an open thread](https://devshipit.com/assets/img/stoop-channel.webp)

A channel with a thread open. The people are sample data.

## The problem

Slack Pro is $8.75 per person a month (slack.com, October 2026). For a team of 30 that is over $3,000 a year for chat, and the messages live on someone else's server.

## What works today

- **Chat.** Public and private channels, direct messages, threads, reactions, pins, scheduled messages, reminders, and search with filters like `from:` and `in:`.
- **Huddles.** Voice and screen sharing for up to six people. The audio goes straight between browsers.
- **Docs.** Several people can edit the same page at once, next to the conversation it belongs to.
- **An assistant that asks first.** It uses your own Anthropic, Google or OpenAI-compatible key, or a local model through Ollama. When it wants to change something, it shows you the change and waits for your yes.
- **Claude over MCP.** Claude can catch you up on a channel or draft a reply, with the same rule: it proposes, a person approves.

## Run it yourself

One command installs it on a Linux server with Docker and 2 GB of memory:

`curl -fsSL https://raw.githubusercontent.com/devag7/stoop/main/infra/install.sh | bash`

You get every feature with no seat limit. Every table that belongs to a workspace has row-level security, and a migration refuses to run if a new table has none.

## What it does not do yet

There is no import from Slack, no camera video in huddles and no native mobile app. No team other than mine has used it yet, so treat it as a beta and keep the backups the installer sets up.

## Questions

### Is Stoop free?

Yes. The hosted version is free for now and needs no card, and the self-hosted version is free with every feature and no seat limit. Paid hosted plans are planned and not on sale yet.

### Can I import my Slack history?

Not yet. There is no Slack importer today.

### What do I need to host it myself?

A Linux server with Docker and 2 GB of memory for a small team. The installer sets up the app, PostgreSQL, sign-in and file storage, and you do not need an account with anyone else.

### Does the AI assistant act on its own?

No. It reads and suggests, and any change it wants to make waits until a person approves it.

---

Canonical page: https://devshipit.com/work/stoop/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
