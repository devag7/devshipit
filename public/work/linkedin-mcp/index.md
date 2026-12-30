# linkedin-mcp: a LinkedIn MCP server

> A LinkedIn MCP server for Claude, Cursor and Codex: 24 tools for profiles, jobs, companies, feed and inbox. Runs on your computer, writes off by default. MIT.

A LinkedIn MCP server for Claude, Cursor, Codex or any MCP client. It has 24 tools for profiles, people, jobs, companies, your feed and your inbox, and it runs on your own computer through your own signed-in Chrome.

[Source on GitHub](https://github.com/devag7/linkedin-mcp) [View on npm](https://www.npmjs.com/package/linkedin-mcp-tools)

- **Role**: Design, development and publishing, solo
- **Built**: June 2026 to now, version 4.5 in December
- **Status**: Published on npm, open source
- **Package**: linkedin-mcp-tools
- **Stack**: TypeScript, Node.js, MCP, Patchright
- **License**: MIT

## Read this first

This is unofficial. Automating LinkedIn breaks its User Agreement and can get your account restricted. The limits below lower that risk, and nothing can remove it.

## Install

You need Node.js 20 or newer and Google Chrome. Sign in once, in a real Chrome window:

`npx -y linkedin-mcp-tools@latest --login`

Then add it to Claude Code:

`claude mcp add linkedin -- npx -y linkedin-mcp-tools@latest`

Claude Desktop, Cursor, VS Code and Codex are covered in the [README](https://github.com/devag7/linkedin-mcp#readme).

## What I built

- **24 tools** that return profiles, people, job and company search, feed, notifications and messages as structured JSON. That is version 4.5 on npm. The code on GitHub has two more, for editing your own profile, which come with the next release.
- **No middleman.** There is no hosted service and no telemetry. Requests go out from your own signed-in Chrome page, and the session stays in a folder on your computer.
- **Writes are off until you turn them on.** Connecting, messaging, posting, reacting and commenting each show a preview first. The approval for that preview lasts five minutes and works for that one action.
- **Limits on every call.** Requests are queued and paced, with daily caps of 20 connections and 50 messages. It stops by itself when LinkedIn shows a security check.
- **Job applications.** It can compare a job post with facts you give it, draft resume points from those facts only, and export a tracker as CSV. It never fills in or submits an application.

## Releases

CI runs on Node 20 and 22 across Linux, macOS and Windows, and each version goes to npm and GitHub Releases from GitHub Actions with trusted publishing.

## Questions

### Is this an official LinkedIn MCP server?

No. It is an independent open-source project and LinkedIn has nothing to do with it. It works through your own signed-in browser session.

### Can my LinkedIn account be restricted for using it?

Yes, it can. LinkedIn's User Agreement does not allow automation. The server paces requests, caps them per day and stops at a security check, which lowers the risk without removing it.

### How do I connect LinkedIn to Claude?

Sign in once with npx -y linkedin-mcp-tools@latest --login, then run claude mcp add linkedin -- npx -y linkedin-mcp-tools@latest. For Claude Desktop, paste the config from the README and restart the app.

### Where does my LinkedIn data go?

It stays between your computer, LinkedIn and the AI assistant you use. There is no server of mine in the middle, and the package sends no telemetry.

### Can it send messages and post for me?

Only if you turn writes on. Even then every message, post or connection request shows a preview, and it goes out after you approve that exact one.

---

Canonical page: https://devshipit.com/work/linkedin-mcp/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
