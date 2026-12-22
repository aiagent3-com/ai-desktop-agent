# Changelog

## 1.25.0

**2FA codes in your account**
- The same codes on aiagent3.com and on every computer you sign in on. The keys are kept encrypted in your account and are not shown again.
- Keys an earlier version saved only on this computer stay there until you click "Move to my account" on the 2FA page.

**Chats**
- Write to a Bot while it works: it takes your message into account at its next step.
- Answers show as formatted text, with buttons to copy them or try again.
- Rename a chat, delete all chats with a Bot, or have old ones deleted after some days. New chats can know the earlier ones.
- A message that looks like a password or key is not sent.

**See where a Bot works**
- The tab a Bot works in carries an "AI" mark, in the app's own browsers and in Chrome.
- Chrome is opened when a Bot needs it and it is closed.
- Bots find buttons and fields again when a page draws them anew.

**All your computers together**
- Devices on aiagent3.com shows the Bots, loops, schedules, browsers, MCP servers, waiting approvals and settings of all your computers in one place.

**Loops, goals and local models**
- Goals go on after a restart, like loops. A run that could not start is tried again.
- Local models get along better with long tasks: broken tool calls, empty answers and repeated steps are noticed.

**Fixes**
- When the app closes during a task, the chat says so at once instead of waiting.
- A finished answer is sent again when aiagent3.com is restarting or busy, so it is not lost.

## 1.24.0

**Workspaces for other agents**
- The aiagent3 MCP now has every Bot's folder: list, read, write, move, delete, copy, import, export and clone repositories. A file somebody changed in the meantime is not overwritten.
- It reaches Bots on your other computers too. The files go straight from one computer to the other.

**Files from the web**
- On the Workspace page of aiagent3.com, upload files, folders and zips into a Bot's folder, or download them. Nothing is replaced unless you say so, and deleted files go to the recycle bin.

**Bots that work together**
- Bots write to each other, wait for answers and hand over folders. A message from a Bot never counts as your approval.

**All your screens**
- Live view and live control show any of your screens, or all of them in one picture.
- Watch and Control are on every Bot's page. Stop on this computer shows in the browser at once, and a short network gap no longer ends the session.

**Fixes**
- Changed files with spaces or letters such as ş and ı show up again, and branch names with dots are complete.

## 1.23.0

**2FA codes**
- An authenticator inside the app: codes with the seconds they have left, one click to copy. Add an account with its key or `otpauth://` address. Keys are encrypted on this computer and never shown again; a Bot reads a code only where you allow it.

**Groups for everything**
- The app's own browsers, your connected Chrome browsers and your 2FA accounts share the same groups and categories. Your Chrome browsers now show on the Browser page too.

**One aiagent3 MCP**
- The local MCP server is now called `aiagent3` and has the tools of the app and of your whole aiagent3.com account: Bots, boards, schedules, memory, sites, teams and more. Deleting something and reading a 2FA code follow your approval setting.

**Browsers that remember**
- Sign-ins stay after the app restarts, also on sites that end them when the browser closes.
- Records: the text of the pages these browsers show and what your Bots do in them, searchable, on this computer only (not encrypted). Switch them off per browser, delete them any time.
- Research: Bots read several pages at once, search the records and save their conclusions as notes.

## 1.22.0

**Browsers inside the app**
- For work outside your Chrome: each browser keeps its own cookies, so you sign in once and your Bots go on from there. Tabs, bookmarks, find, zoom and the usual shortcuts work like in Chrome.
- Sort them in groups and categories, hide the ones you do not need. Bots search them by group and see which one has cookies for a site. Load errors come back as they are.

**Loops and schedules**
- A page of its own for every Bot's loop or goal. They continue after a restart; Settings has the time between runs, a run limit and what happens on an error.
- Schedules on this computer run Claude Code or Codex at the time you choose, while the app is open.

**Control from other agents**
- A local MCP server (off until you turn it on in Settings, protected by a key) lets other agents run your Bots, loops, tasks, schedules, browsers and tools. Approvals stay with you.

**In sync with aiagent3.com**
- Chats, Bots and settings changed on one side show on the other at once.
- On the web, Devices lists each computer's Bots, loops, schedules and browsers, and a Bot's page can show and control this screen.

**Languages**
- New: Deutsch, Italiano, Nederlands, Polski, Svenska, Türkçe. 17 languages in all.

Versions 1.15 to 1.21: see [Releases](https://github.com/aiagent3-com/ai-desktop-agent/releases).

## 1.14.0

Use your Chrome from the chat, manage your extensions, and steadier Kanban.

- **Chrome from the chat:** pick one of your connected Chrome extensions ("Chrome A7K2") under the message, and the Bot works in that browser. "Add a Chrome extension…" opens the extension page.
- **Manage extensions:** rename them (the code stays in the name, so it still matches the popup) and remove them from your account. Old "Chrome on Windows" names become "Chrome A7K2" by themselves; a name you gave is kept.
- **Kanban:** tasks are written in your account's language; only Bots whose Claude Code / Codex is connected on this computer advance (the others say why their cards wait); nothing new starts while everything is paused, and resuming advances at once; a card opens its board on aiagent3.com.
- **Sign-in:** when this computer is removed or signed out on the web, the app signs out right away.

## 1.13.0

The Chrome extension gets its own page, and each extension its own name.

- **Chrome extension in the sidebar:** a page of its own lists your extensions by name, code and MCP server, online or not, and adds the built-in extension to Chrome or Edge.
- **Each extension has its own name:** the extension (now 1.2.0) makes a code once, like A7K2, and is named after it: "Chrome A7K2". Its toolbar popup shows the same name and code, so you can match them. Its MCP server is `chrome-a7k2` and Bots call its tools as `desk_chrome_a7k2__*`, so an action there is plainly done in Chrome. Ask a Bot to work in "Chrome A7K2" and it uses that browser.
- **One Chrome MCP:** the "Chrome (your sessions)" entry is gone from the MCP catalog; the built-in extension is the Chrome MCP.
- An extension signed in before 1.2.0 keeps its old name until you sign out and in again from its popup (after reloading it on the extensions page).

## 1.12.0

Full control over your Bots, workers and their Kanban boards on this computer.

- **Kanban boards in the app:** the AI clients page shows the boards of this computer's Bots (Doing, To do, Review per Bot). Every 2 minutes (you choose the interval, or turn it off; Check now does it at once) finished cards close and each free Bot starts its next To do card. A card waiting for your reply waits for you.
- **Stop at once:** every task in the "In use now" bar has Stop; Stop on the Bots page also ends the Claude Code / Codex process right away.
- **Pause everything:** one switch in the sidebar. Local tools refuse and Claude Code / Codex take no new tasks; running tasks go on until you stop them.
- **Workers:** each AI client shows the Bots it runs on this computer (with their agents) and every task it runs now, each with Stop.

## 1.11.0

The app is about your Bots on this computer, and shows live when they use it.

- **In use now:** when a Bot uses this computer (a task Claude Code or Codex runs here, or a call to one of its MCP tools), a bar at the top of every page shows it live, with the answer streaming. Click it to open Bots.
- **Tasks from the web stream in the app:** a task asked on aiagent3.com for a Bot on this computer streams into that Bot's chat here, too.
- **Built around this computer's Bots:** the Bots page lists the Bots bound to this computer first. An open Bot shows its agents and the MCP servers each one uses, then its chats.
- **Digital twins removed:** the twins page, its board and terminal and the twin file import are gone; the app is smaller. The app opens on Bots (signed out: AI clients), and the sign-in dialog opens from the sidebar.

## 1.10.0

Chats like ChatGPT, one approval instead of two, and the browser extension inside the app.

- **Chats like ChatGPT:** every Bot has a New chat and its past chats in the sidebar tree. Delete a chat from its header. The Bot remembers earlier chats and its memory.
- **Approvals: Ask me first / Automatic** in the chat composer. Automatic still asks before anything irreversible or that spends money.
- **No double approval:** an action approved in the chat, and read-only actions (screenshot, reading files), are not asked again on this computer. This fixes `desk_computer__screenshot` hanging.
- **Browser extension in the app:** MCP page → Browser extension. "Open in Chrome / Edge" copies the extension to the app's workspace folder, copies its path and opens the extensions page (Developer mode → Load unpacked → paste). The signed-in browsers are listed. With the extension in several browsers, each one has its own tools, so a Bot controls the browser you ask for.
- Computer control (screen, mouse, keyboard) is on by default for new installs.
- Fixes: Stop really stops the task; the Bots page no longer locks after an approval; a pending approval shows again when you reopen a chat; a streaming answer no longer shows twice; Claude Code / Codex answers are retried if the network drops, and up to 3 tasks run at once per client.

## 1.9.0

A simpler app: Agent apps are gone from the desktop.

- **Agent apps removed.** The "Agent apps" page, its agent windows and the "Open in desktop app" links are removed. The sidebar now holds Bots, Digital twins, AI clients, MCP & workers, Local approvals and About. Agent apps stay on aiagent3.com.

## 1.8.0

Bots that act through aiagent3's MCP tools, with agents, their own computer, and visible thinking.

- **Full control through MCP.** Claude Code and Codex Bots now reach every aiagent3 tool through one MCP server: boards (cards, comments), computer control, Chrome, your MCP apps and connectors, and handing work to another Bot. Each call goes through your approvals; one that needs a decision waits for it instead of failing, and you can allow or deny it right in the chat.
- **Thinking, live.** Claude Code Bots stream their thinking into a collapsible "Thinking" block, in the app and on the web. Codex does not share its reasoning text.
- **Tool cards.** Every tool call shows as a card under the reply, with its result.
- **One computer per Bot.** A Claude Code or Codex Bot belongs to one computer: the first one that answers it is saved, and you can change it in the Bot's settings (app or web). Schedules and handoffs from the web run on that computer.
- **Agents inside a Bot.** Define up to 8 agents per Bot: name, when to use it, instructions, and which MCP servers it may reach. On Claude Code they run as real subagents limited to those servers. Bot files carry the agents too.
- **MCP servers in view.** The Bot form lists the MCP servers the Bot uses, with their tools.
- **Fix:** Codex Bots failed to start on Windows when Codex was installed under "Program Files".

## 1.7.0

Clear errors, a Bots tree with chat history, and Bot import/export.

- **Real error messages.** When Claude Code or Codex cannot answer, the chat now shows the client's own error under the reply (for example "this model is not supported with a ChatGPT account"), in the app and on the web, instead of a general message.
- **Models that work.** A model your Codex account refuses is removed from the Bot's model list, so it is not offered again.
- **Bots as themselves.** Claude Code and Codex run your Bots without your own personal hooks, plugins, MCP servers and CLAUDE.md, so answers follow the Bot's job.
- **Errors in the console.** Every error of the app (aiagent3 calls, Claude Code / Codex runs, updates) is written to the console: press F12 or Ctrl+Shift+I.
- **Bots tree.** The Bots list is a tree: open a Bot to see its chat history under it, with each task's status; click one to jump to its answer.
- **Import / Export.** "Import" next to "New Bot" creates a Bot from a Bot file with all its settings (name, job, label, color, who runs it, model); "Export" saves a Bot to a file.

## 1.6.0

Your Bots in the app, run by aiagent3 cloud, Claude Code or Codex, with answers that stream in.

- **Bots, in the app.** A new Bots page replaces the web workspace: your Bots on the left, each with where it runs and its model. Chat with full history, see past tasks under History, and define a Bot in three steps: name and job, who runs it (aiagent3 cloud on api14, Claude Code or Codex, with whether that client is connected on this computer), and the model.
- **Claude Code and Codex run directly.** Connect them under AI clients; Bots set to them run on this computer: the app starts Claude Code or Codex itself and the answer streams into the app and the web chat. No MCP setup and no loop command. Pause, resume or disconnect here or on the web (Workers).
- **The right models.** Claude Code Bots offer Claude Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.2; Codex Bots offer the models your ChatGPT account can use.
- **Updates in the background.** New versions download by themselves and the app restarts into them when no Bot task, approval or terminal is running. About still offers "Restart now".
- **A new icon** for the app and the tray.

## 1.5.0

A clearer menu, and Claude Code and Codex on your computer as AI clients.

- **Menu on the left.** Every area of the app is in one sidebar: Work (digital twins, agent apps), This computer (AI clients, MCP and workers, local approvals) and aiagent3 (web workspace, about), with your account state at the bottom. Areas that need your account are marked; choosing one asks you to sign in.
- **AI clients.** See whether Claude Code and Codex are installed, signed in to their own AI service and connected to aiagent3. The next step is one button: install, sign in, or connect. "Test" sends a one-word question to prove the AI service works from this computer. Connected clients take your twins' and boards' cards, even when the platform AI is not connected.

## 1.4.0

An About page with remote updates, and no sign-in screen at start.

- **About.** Open it from the header or the tray menu, signed in or not: version, build, release channel, Electron / Chromium / Node / V8, this computer (OS, CPU, memory), account and connection (server, connected, local-action setting, approvals, folders, MCP servers, computer control, twins) and links. Copy all details for support, or open the data folder.
- **Update from the app.** Check for updates, watch the download progress, then "Restart and update" to move to the latest version. The app still checks at start and every 6 hours.
- **No direct sign-in.** The app opens on the demo; it asks you to sign in only when you do something that needs your account.

## 1.3.0

Your agents can now see and control your computer, and your Chrome.

- **Computer control, built in.** Switch on "Computer control (built in)" on the MCP page: agents take screenshots of your screen and use the mouse and keyboard (click, drag, type, keys, scroll, windows). Every action returns a fresh screenshot and follows your device's approval setting (by default you approve each action). No extra install needed.
- **Agents see the screenshots.** Screenshots from the desktop and from other MCP tools now reach the agent as images.
- **aiagent3 for Chrome.** `aiagent3-chrome-extension.zip` connects your Chrome to your account: agents read and control your tabs (screenshots, page reading, real clicks and typing) with an approval window for each action and a pause switch. Install: unzip, open chrome://extensions, turn on Developer mode, Load unpacked, choose the folder.

## 1.2.0

Look around first, sign in when you need to.

- **Fixed: signing in from the desktop app.** The sign-in link coming back from the browser was dropped, so the app never connected. It now connects as soon as you approve this computer on aiagent3.com.
- **Opens on a demo.** Without an account the app shows a demo digital twin with a sample Kanban board. The sign-in dialog appears only when you do something: import a twin, add or move a card, open the terminal or another page.
- **Get started on aiagent3.com.** A step-by-step page (account, digital twin file, desktop app) that links to the app.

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
