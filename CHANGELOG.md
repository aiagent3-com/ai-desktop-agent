# Changelog

## 1.1.0

Digital twins: your digital workforce, controlled from your desktop.

- **Digital twins in tabs.** A twin is a team of AI agents (software: developer, reviewer, QA; customer acquisition: project manager, sales, marketing) with its own models, rules, limits and approvals.
- **JSON import, checked.** Generate a twin file on [aiagent3.com](https://aiagent3.com) and import it; files that do not match the twin schema are refused with the exact fields to fix.
- **Kanban board per twin.** Give tasks as cards; agents finish into Review and only your Approve moves a card to Done.
- **Terminal per twin, with Claude CLI and Codex CLI.** A real interactive terminal in the twin's workspace; Claude Code and Codex started there read the twin's instructions (AGENTS.md / CLAUDE.md), get its MCP servers and work its Kanban queue.
- **Local model with enforced limits.** A local model (Ollama, LM Studio) works only the twin's board, with the twin's model, prompt and rules, and stops a card at the step, token or time limit.
- **Where it runs.** Each twin declares local, remote or hybrid execution; remote twins are refused on the desktop.
- Critical actions (merge, deploy, ad spend, messages to customers, public posts) always wait for a human.
- Sign in with your aiagent3.com account (email and password); no other account is needed.

## 1.0.0

First public release of the aiagent3 AI desktop agent.

- Sign in with your aiagent3.com account.
- AI agents (Bots) on your desktop, with live steps and local approvals.
- Computer use in the folders you allow: commands and files, pause and revoke at any time.
- Agent apps hub with credits per agent.
- Workers: local model, Claude Code and Codex.
- MCP servers: catalog, JSON import, custom stdio and HTTP servers.
- Quick ask shortcut, tray, start at login and automatic updates.
