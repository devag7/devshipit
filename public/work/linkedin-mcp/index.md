# linkedin-mcp

> Case study: linkedin-mcp, a 24-tool LinkedIn integration for AI assistants with a built-in safety layer, open source and published on npm as linkedin-mcp-tools.

A Model Context Protocol server that gives AI assistants structured LinkedIn data (profiles, people, jobs, companies, feed and inbox) through 24 tools, with a safety layer that keeps every call within conservative limits.

[Source on GitHub](https://github.com/devag7/linkedin-mcp) [View on npm](https://www.npmjs.com/package/linkedin-mcp-tools)

- **Role**: Design, development and publishing, solo
- **Built**: June 2026, version 4.4 in October 2026
- **Status**: Published on npm, open source
- **Package**: linkedin-mcp-tools
- **Stack**: TypeScript, Node.js, MCP, Patchright
- **License**: MIT

## The problem

AI assistants are useful for job search, recruiting and networking work, but they can only act on LinkedIn if something exposes it to them in a form they can call safely. Plain API calls are blocked, and tools that click through the page are slow and fragile. I built that layer.

## What I built

- **24 tools** that return LinkedIn profiles, people, job and company search, feed and messaging as structured JSON.
- **A real browser session**: a persistent Chrome profile driven by Patchright, with requests made from the signed-in page instead of clicking through it.
- **A safety layer on every call**: a queue, pacing, daily budgets and a circuit breaker. Writes (connect, message, post, react, comment) are off by default and need a preview token and an explicit confirmation.
- **Job search helpers**: a local application tracker with CSV export, a follow-up queue, interview practice and draft resume bullets built only from evidence the user supplies.
- **Released with care**: CI on Node 20 and 22 across Linux, macOS and Windows, and every version published to npm and GitHub Releases from GitHub Actions with trusted publishing.

---

Canonical page: https://devshipit.com/work/linkedin-mcp/  
Site guide for agents: https://devshipit.com/llms.txt  
Contact: hello@devshipit.com
