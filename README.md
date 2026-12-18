# aitools

Free, open-source tools for building with coding agents (Claude Code, Codex, Cursor and others), grouped by what they help with.

Every tool folder is a git submodule: a link to the original repository at a pinned commit. Nothing is copied or re-hosted, and each tool keeps its own licence.

<!-- tools:start -->

### Codebase context
Help your agent see how the whole repo connects before it changes anything.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Graphify**](https://github.com/Graphify-Labs/graphify)<br><sub>by Graphify Labs</sub> | Turns your codebase, SQL schemas, configs and docs into one knowledge graph your agent can query, so it sees what a change touches before it makes it. | Apache-2.0 | 162k | `uv tool install graphifyy && graphify install` |

### Agent workflow
Make the agent plan, test and change only what it should.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Claude Code Router**](https://github.com/musistudio/claude-code-router)<br><sub>by musistudio</sub> | A local gateway for Claude Code and other agents: route requests across providers and models (OpenRouter, DeepSeek, any OpenAI-compatible endpoint such as a local Ollama), with routing rules and fallbacks, so cheap steps go to cheap or local models. | MIT | 38.6k | `npm install -g @musistudio/claude-code-router@latest && ccr ui` |
| [**last30days**](https://github.com/mvanhorn/last30days-skill)<br><sub>by mvanhorn</sub> | A skill that researches any person, company or topic across Reddit, X, YouTube, Hacker News, Polymarket and the web from the last 30 days and writes one brief ranked by real engagement. Reads a company's careers page too. | MIT | 85.5k | `/plugin marketplace add mvanhorn/last30days-skill   (then /plugin install last30days in Claude Code)`<br>`/last30days <company or topic>` |
| [**Plannotator**](https://github.com/backnotprop/plannotator)<br><sub>by backnotprop</sub> | Your coding agent's plans open in the browser: highlight, cross out and comment on steps, then send it all back in one click so the agent rewrites the plan before it touches code. Also reviews diffs and PRs. Runs locally. | Apache-2.0 | 17.6k | `curl -fsSL https://plannotator.ai/install.sh \| bash`<br>`/plugin marketplace add backnotprop/plannotator   (then /plugin install plannotator@plannotator in Claude Code)` |
| [**improve**](https://github.com/shadcn/improve)<br><sub>by shadcn</sub> | An Agent Skill: your most capable model audits the repo and writes self-contained plans, cheaper models execute them in an isolated worktree, and the big model reviews the diff. It never edits your code itself. | MIT | 12.3k | `npx skills add shadcn/improve`<br>`/improve   (then /improve execute 001 to hand a plan to a cheaper model)` |
| [**gstack**](https://github.com/garrytan/gstack) | Garry Tan's Claude Code setup: slash-command roles from CEO to QA. /review finds bugs that pass CI but fail in production, /qa tests in a real browser, /office-hours asks six forcing questions. | MIT | 145k | `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` |
| [**Worktrunk**](https://github.com/max-sixty/worktrunk) | Git worktree CLI for parallel AI agents: each agent gets its own folder and branch (`wt switch -x claude -c <branch>`), and `wt merge` squashes, rebases, merges and cleans up. | Apache-2.0 | 13.1k | `brew install worktrunk && wt config shell install`<br>`winget install max-sixty.worktrunk` |
| [**mattpocock/skills**](https://github.com/mattpocock/skills) | Skills for real engineers. Includes grill-me: the agent interviews you about the plan, one round of recommended answers at a time, until nothing is left to guess. | MIT | 352k | `claude plugin install mattpocock-skills@claude-plugins-official`<br>`npx skills@latest add mattpocock/skills` |
| [**Superpowers**](https://github.com/obra/superpowers)<br><sub>by Jesse Vincent</sub> | A library of skills that makes the agent brainstorm, write a plan, work test-first in a git worktree and review itself before it calls a branch done. | MIT | 340k | `/plugin install superpowers@claude-plugins-official` |
| [**Karpathy-inspired CLAUDE.md**](https://github.com/multica-ai/andrej-karpathy-skills) | One CLAUDE.md built from Andrej Karpathy's notes on LLM coding mistakes: think before coding, keep it simple, make surgical changes, loop until tests pass. | see repo | 242k | `curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md` |

### Agent memory
Let your agent remember past sessions instead of starting from zero.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**billion-context**](https://github.com/ranxianglei/billion-context) | Context compression for long agent sessions. Runs locally in front of the model API; the model folds old turns into detailed summaries and unfolds them when it needs the exact words. | see repo | 9.5k | `npm install -g billion-context`<br>`bili claude` |
| [**claude-mem**](https://github.com/thedotmack/claude-mem)<br><sub>by Alex Newman</sub> | Captures what your coding agent does, compresses each session into notes and injects the relevant ones next time. Stored in SQLite on your machine; note-writing uses a model (your plan, your key, or their hosted option). | Apache-2.0 | 123k | `npx claude-mem install` |

### Computer use
Let your agent operate apps and desktops that have no API.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Opensky**](https://github.com/saadkamal/opensky)<br><sub>by saadkamal</sub> | Desktop agent for Windows, macOS and Linux that you control by voice or text: it opens apps, points, clicks, scrolls and types, and asks before steps like sending, paying or deleting. Works with a ChatGPT sign-in, an API key or a local model. MIT. | MIT | 5.3k | `Download the installer from https://github.com/saadkamal/opensky/releases` |
| [**Freefall**](https://github.com/walidboulanouar/freefall)<br><sub>by walidboulanouar</sub> | Voice and screen agent for Macs with Apple silicon that works with OpenAI, Anthropic, Gemini, OpenRouter or a local model. Has a dry-run mode that clicks nothing and asks before actions you can't undo. Windows and Linux previews. MIT. | MIT | 28.5k | `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh \| sh` |
| [**DeskDive**](https://github.com/lymvista/DeskDive)<br><sub>by lymvista</sub> | Voice and text computer-use agent in one native Rust binary of about 17 MB, for Linux, Windows and macOS. Runs with Gemini, DeepSeek, Ollama and other models, and as an MCP server for Claude Code, Codex and Cursor. Apache-2.0. | Apache-2.0 | 2.7k | `curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh \| sh`<br>`deskdive doctor --json` |
| [**Agent S**](https://github.com/simular-ai/Agent-S)<br><sub>by Simular</sub> | An open-source computer-use agent for your desktop apps, files and Terminal. The macOS app has a fully private mode: Sandbox on This Mac (a Linux VM) with a local Ollama model; real-desktop mode asks for approval before actions. Windows app is a preview. | Apache-2.0 | 13.2k | `Download the desktop app from github.com/simular-ai/Agent-S/releases (macOS Apple Silicon; Windows preview), or: pip install gui-agents` |
| [**Browser Use**](https://github.com/browser-use/browser-use)<br><sub>by browser-use</sub> | The open-source browser agent: give it a task and it does it in a real browser. Works with a local Chrome and local models through Ollama. | MIT | 124k | `uv tool install browser-use==1.0.11 && browser-use skill install` |
| [**Nod**](https://github.com/n8n-io/nod)<br><sub>by n8n</sub> | Open-source personal agent with its own computer and browser: chases invoices, preps calls, cancels trials, and asks before it acts. Emails and web pages reach the model as data, not instructions; payments and spending limits are checked by its server. | Apache-2.0 | 7.7k | `Download the Mac or Windows app from the latest GitHub release`<br>`git clone https://github.com/n8n-io/nod.git && cd nod && corepack enable && pnpm start   (from source: Node.js 24.21+, pnpm, Docker)` |
| [**CLI-Anything**](https://github.com/HKUDS/CLI-Anything)<br><sub>by HKUDS</sub> | Makes desktop software agent-native: turns apps like LibreOffice, GIMP, Blender, OBS and Zoom into command-line tools your agent runs itself, no clicking. Install ready-made CLIs from its hub or build one for any app. | Apache-2.0 | 74.5k | `pip install cli-anything-hub && cli-hub install gimp`<br>`In Claude Code: /plugin marketplace add HKUDS/CLI-Anything, then /plugin install cli-anything` |
| [**AI YouTube Shorts Generator**](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator)<br><sub>by Anil-matcha (SamurAIGPT)</sub> | Open-source Opus Clip alternative: transcribes a long video or stream, scores every moment for hooks and emotional peaks with an LLM, and cuts the best into 9:16 shorts. No watermark, no per-clip credits. | MIT | 6.8k | `pip install -r requirements.txt && pip install -r requirements-local.txt`<br>`python main.py "stream.mp4" --mode local --num-clips 5   (OpenAI or Gemini key in .env)` |
| [**agent-desktop**](https://github.com/vercel-labs/agent-desktop) | Computer use for AI agents: reads desktop apps through the OS accessibility tree, so every button and field gets a ref to act on. Snapshot, act, snapshot again; runs in the background. macOS, Windows, Linux. | Apache-2.0 | 29.2k | `npm install -g agent-desktop` |

### Data and SQL
Give your agent the meaning of your data before it writes a query.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Claude Trading Skills**](https://github.com/tradermonty/claude-trading-skills)<br><sub>by tradermonty</sub> | 74 Claude Code skills for individual investors: market checks, risk limits, position sizing, a drawdown circuit breaker, journaling and a pre-trade discipline gate. Buy/sell decisions stay with you; not financial advice. | MIT | 11.1k | `git clone https://github.com/tradermonty/claude-trading-skills`<br>`cp -r claude-trading-skills/skills/pre-trade-discipline-gate ~/.claude/skills/   (repeat per skill)` |
| [**Sure**](https://github.com/we-promise/sure)<br><sub>by we-promise (community fork of Maybe Finance)</sub> | A full personal finance app you self-host for free: import bank statement CSVs, rules sort every transaction into categories, budgets show where the money went. Your data stays on your machine. | AGPL-3.0 | 19.6k | `curl -fsSL -o compose.yml https://raw.githubusercontent.com/we-promise/sure/main/compose.example.yml`<br>`docker compose up -d   (after setting SECRET_KEY_BASE and POSTGRES_PASSWORD in .env; then open localhost:3000)` |
| [**Auto-Ontology**](https://github.com/NVIDIA/auto-ontology) | Builds a map of what your database means (terms, reviewed SQL, safe joins) so agents look things up before writing SQL and say when the data can't answer. MCP server, 10 database engines, any OpenAI-compatible model. | Apache-2.0 | 20.5k | `git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology && docker compose up -d --build` |

### Cloud
Current, official instructions for the cloud platforms your agent builds on.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Google Agent Skills**](https://github.com/google/skills) | Google's official agent skills for Gemini API, Cloud Run, BigQuery, Firebase, GKE and 150+ more products. Pick the ones you need with npx skills, or install as Claude Code / Codex plugins. | Apache-2.0 | 26.2k | `npx skills add google/skills` |

### Security
Audit your code and the skills you install.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Decepticon**](https://github.com/BitterSecurity/Decepticon)<br><sub>by BitterSecurity</sub> | AI red team for your own app: you approve the targets, it attacks them like a real intruder from an isolated Kali Linux sandbox, and it writes up each finding with evidence. Works on its own or from Claude Code and Codex. Only for systems you own or have written permission to test. Apache-2.0. | Apache-2.0 | 19.7k | `curl -fsSL https://decepticon.red/install \| bash   (Windows PowerShell: irm https://decepticon.red/install.ps1 \| iex)`<br>`decepticon onboard` |
| [**Safe Chain**](https://github.com/AikidoSec/safe-chain)<br><sub>by Aikido</sub> | Checks every npm, pnpm, yarn, bun, pip, uv or poetry install (deep dependencies too) against a malware feed through a local proxy, and holds back versions published in the last 48 hours. Free, no token. AGPL-3.0 (commercial licence also offered). | see repo | 2k | `curl -fsSL https://github.com/AikidoSec/safe-chain/releases/download/1.5.31/install-safe-chain.sh -o /tmp/install-safe-chain.sh && sh /tmp/install-safe-chain.sh   (verify the SHA-256 from the README first)`<br>`npm safe-chain-verify   (after restarting the terminal)` |
| [**OpenSandbox**](https://github.com/opensandbox-group/OpenSandbox)<br><sub>by Agentic AI Foundation</sub> | Runs AI agents like Claude Code in isolated sandboxes on Docker or Kubernetes. Its Credential Vault keeps real keys outside: the agent sees fake values and the real auth header is injected on allowed outbound requests. | Apache-2.0 | 18.5k | `uvx opensandbox-server init-config ~/.sandbox.toml --example docker && uvx opensandbox-server`<br>`pip install opensandbox-mcp   (connect to Claude Code or Cursor)` |
| [**Open Code Review**](https://github.com/alibaba/open-code-review)<br><sub>by Alibaba</sub> | Alibaba's internal AI code reviewer, open-sourced: reads your Git changes or whole files and leaves line-level comments, with built-in rules for SQL injection, XSS and crashes. CLI or skills for Claude Code, Cursor, Codex. | Apache-2.0 | 59.6k | `npm install -g @alibaba-group/open-code-review && ocr config provider && ocr review`<br>`npx skills add alibaba/open-code-review   (skills for Claude Code, Cursor, Codex)` |
| [**Claude BugHunter**](https://github.com/elementalsouls/Claude-BugHunter)<br><sub>by elementalsouls (Sachin Sharma)</sub> | Skill bundle that turns Claude Code into a bug-bounty researcher: 83 skills and 15 commands built from 681 disclosed reports across 24 bug classes. Use on apps you own or are authorized to test. | MIT | 39.4k | `/plugin marketplace add elementalsouls/Claude-BugHunter`<br>`/plugin install claude-bughunter@elementalsouls` |
| [**AiSOC**](https://github.com/beenuar/AiSOC) | Self-hosted AI security operations center: groups related alerts into incidents, an agent investigates each one, every step goes into a ledger, and responses wait for approval. Runs a small local model with no API keys. | AGPL-3.0 | 9.1k | `git clone https://github.com/beenuar/AiSOC && cd AiSOC && make up` |
| [**SkillSpector**](https://github.com/NVIDIA/SkillSpector)<br><sub>by NVIDIA</sub> | Scans an agent skill for hidden instructions, key stealing and shady dependencies before you install it. 0-100 risk score. | Apache-2.0 | 30k | `uv tool install git+https://github.com/NVIDIA/skillspector.git` |
| [**Security Audit skill**](https://github.com/cloudflare/security-audit-skill)<br><sub>by Cloudflare</sub> | Runs a staged security audit of your codebase with any coding agent and writes verified findings. | MIT | 88.7k | `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` |
| [**pqaudit**](https://github.com/PQCWorld/pqaudit)<br><sub>by PQCWorld</sub> | Scans a codebase and its dependencies for cryptography a quantum computer could break (RSA, ECDSA, Ed25519, ECDH, DH) and can probe live TLS and SSH endpoints. Outputs CycloneDX CBOM and SARIF, and has a CI mode. | MIT | 4 | `npx pqaudit .`<br>`npx pqaudit . --scan-endpoint yoursite.com:443` |
| [**age**](https://github.com/FiloSottile/age)<br><sub>by Filippo Valsorda</sub> | A simple file encryption tool with small explicit keys. Since v1.3.0 its keys are post-quantum (hybrid ML-KEM) by default. | BSD-3-Clause | 25k | `brew install age`<br>`age-keygen -o key.txt`<br>`tar czf - backups \| age -r <public key> > backups.tar.gz.age` |
| [**Snyk Agent Scan**](https://github.com/snyk/agent-scan)<br><sub>by Snyk</sub> | Finds the agents, MCP servers and skills on your machine (Claude Code, Cursor, VS Code, Gemini CLI and more) and checks them for prompt injection and poisoned tools. Needs a free Snyk API token. | Apache-2.0 | 3.4k | `export SNYK_TOKEN=your-api-token-here`<br>`uvx snyk-agent-scan@latest` |
| [**Canarytokens**](https://github.com/thinkst/canarytokens)<br><sub>by Thinkst Applied Research</sub> | Tripwires you plant in files, configs and clouds: a fake AWS key, MCP config, document or URL that emails you the moment someone uses it. Free hosted version at canarytokens.org, or self-host with Docker. | see repo | 2.3k | `Create a token at https://canarytokens.org`<br>`Put the fake key in your agent's config` |

### Design
Stop shipping pages that look AI-generated.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Cinetic**](https://github.com/Leonxlnx/cinetic)<br><sub>by Leon Lin</sub> | Motion design skill for coding agents: describe a launch or a feature, and it helps the agent write the script, animate it, cut it to music and check the export. You get the film and the code to change it. MIT. | MIT | 3.3k | `npx skills add Leonxlnx/cinetic --skill cinetic-studio` |
| [**Impeccable**](https://github.com/pbakaus/impeccable)<br><sub>by Paul Bakaus</sub> | A design vocabulary for your agent: steer UI with commands like bolder, quieter and polish, then critique and audit it to catch AI slop before it ships. | Apache-2.0 | 128k | `npx impeccable install`<br>`/impeccable init` |
| [**Hallmark**](https://github.com/Nutlope/hallmark)<br><sub>by Together AI</sub> | A design skill for Claude Code, Codex, Cursor and OpenCode that audits a page for the AI tells, then redesigns it. | MIT | 71.2k | `npx skills add nutlope/hallmark -g` |
| [**Taste Skill**](https://github.com/Leonxlnx/taste-skill)<br><sub>by Leon Lin</sub> | Gives the agent an art direction, real photos from open collections and a browser check, so new pages and app screens don't come out generic. | MIT | 131k | `/plugin marketplace add Leonxlnx/taste-skill`<br>`/plugin install taste-skill@taste-skill` |

### Testing
Keep agents honest about tests and CI.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Mobilerun**](https://github.com/droidrun/mobilerun)<br><sub>by droidrun</sub> | An open-source agent that controls a real Android phone or iPhone over USB: it taps through your app like a real user, or handles apps with no API (reviews, expenses, cross-posting). Works with Ollama, OpenAI, Anthropic, Gemini and xAI models. | MIT | 10.4k | `Spare phone with USB debugging + ADB installed, then: uv tool install mobilerun && mobilerun setup && mobilerun configure && mobilerun run "Open my app and sign up with a test email"` |
| [**Chrome DevTools MCP**](https://github.com/ChromeDevTools/chrome-devtools-mcp)<br><sub>by Chrome DevTools team (Google)</sub> | Gives your coding agent a real Chrome: open pages, emulate a phone screen with touch, click and type, take screenshots, and read console errors and network requests, so it checks what it built instead of only reading the code. | BSD-3-Clause | 63.9k | `claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest   (any MCP client: npx -y chrome-devtools-mcp@latest; Node.js LTS + current Chrome)` |
| [**OpenSRE**](https://github.com/Tracer-Cloud/opensre)<br><sub>by Tracer-Cloud</sub> | Open-source CI/CD reliability agent: reads a failed CI run, separates flaky failures from broken code, traces the cause and pushes a fix for you to review. Also investigates production incidents. Self-hostable. | Apache-2.0 | 18.4k | `curl -fsSL https://install.opensre.com \| bash -s -- -gh`<br>`opensre   (then point it at the failing checks)` |
| [**App Store Compliance**](https://github.com/mjmirza/app-store-compliance)<br><sub>by mjmirza</sub> | Pre-submission guard for iOS and Android: scans your project against 117 documented App Store and Google Play rejection reasons in about a second, prints BLOCKED or CLEAR with fixes, and can stop uploads from your coding agent. | see repo | 12k | `git clone https://github.com/mjmirza/app-store-compliance ~/repositories/app-store-compliance`<br>`bash ~/repositories/app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh "/path/to/your/app"` |
| [**Floci**](https://github.com/floci-io/floci) | Free local AWS emulator: point your SDK, CLI or Terraform at localhost:4566 and 100+ services (S3, DynamoDB, Lambda, SQS...) answer on your machine. No account, no auth token. | MIT | 32.6k | `floci start`<br>`docker run -d -p 4566:4566 floci/floci:latest` |
| [**CI test-count guard**](testing/ci-test-count-guard/)<br><sub>recipe in this repo</sub> | Rules for AGENTS.md plus a CI step that fails when the test count drops, so an agent can't delete failing tests to go green. | MIT |  | [setup](testing/ci-test-count-guard/README.md) |

### SEO
Audit how search engines and AI search see your site.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Claude SEO**](https://github.com/AgriciDaniel/claude-seo)<br><sub>by Agrici Daniel</sub> | An SEO audit toolkit for Claude Code: technical SEO, content quality, structured data and AI-search readiness. Optional extensions need your own third-party accounts. | MIT | 36.2k | `/plugin marketplace add AgriciDaniel/claude-seo`<br>`/plugin install claude-seo@agricidaniel-claude-seo`<br>`/seo setup` |

### Smart home
Let your agent read and change your home automations.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**ha-mcp**](https://github.com/homeassistant-ai/ha-mcp)<br><sub>by Unofficial Home Assistant AI Toolkit</sub> | An MCP server for Home Assistant: Claude, ChatGPT or any MCP client can read and change your automations, scenes, dashboards, lights, locks and cameras (87 tools). | MIT | 8.5k | `Home Assistant 2026.11+: Settings → Marketplace → HA-MCP → Install (2026.8+: HACS → HA-MCP)`<br>`Settings → Devices & Services → Add Integration → HA-MCP Server, then paste its connect URL into your AI client` |

### Career
Fix your CV and apply to fewer, better-fit jobs.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**career-ops**](https://github.com/career-ops-hq/career-ops)<br><sub>by santifer (career-ops-hq)</sub> | An open-source job search agent in your AI CLI: scans company job boards, scores each job against your CV and tells you to skip weak fits, tailors your CV and cover letter. You press Submit. | MIT | 89.3k | `npx @santifer/career-ops init`<br>`cd career-ops && claude   (then /career-ops scan)` |
| [**Reactive Resume**](https://github.com/reactive-resume/reactive-resume)<br><sub>by reactive-resume</sub> | A free, open-source, privacy-first resume builder: import your old CV or LinkedIn export, check it, export PDF, Word, Markdown or JSON. | MIT | 46.7k | `rxresu.me (free account) or self-host with Docker`<br>`Import → check → Export as Markdown for career-ops` |

### Local AI
Run open models on your own machine so private data never leaves it.

| Tool | What it does | Licence | Stars | Install |
|---|---|---|---|---|
| [**Magnitude**](https://github.com/magnitudedev/magnitude)<br><sub>by magnitudedev</sub> | Desktop app and CLI that runs open models on your own computer: measures your hardware, recommends models that run well on it, streams larger mixture-of-experts models from RAM and SSD, and connects to Claude Code, Codex, OpenCode and other agents. Apache-2.0. | Apache-2.0 | 22.1k | `Download the installer from https://magnitude.dev/download   (CLI only, macOS/Linux: curl -fsSL https://magnitude.dev/install.sh \| sh)`<br>`magnitude models recommend` |
| [**llmfit**](https://github.com/AlexsJones/llmfit)<br><sub>by AlexsJones</sub> | One command that checks your CPU, RAM and GPU and shows which open models will run well on your machine; pairs with Ollama, LM Studio, llama.cpp and MLX to run them offline. | MIT | 41.5k | `winget install --exact --id AlexsJones.llmfit   (macOS/Linux: brew install AlexsJones/llmfit/llmfit; any OS: uv tool install -U llmfit), then run: llmfit` |

<sub>53 tools · numbers from the GitHub API, synced 2026-12-18. Each linked folder is a git submodule pinned to the last checked commit.</sub>
<!-- tools:end -->

## Get the code
Every name in the tables links to the tool's own repository. To clone the tools as well:
```bash
git clone --recursive --shallow-submodules https://github.com/shikharjaiswal-in/aitools.git
```
A plain `git clone` gives just this list.

## Suggest a tool
Open an issue with the repository link and what it does. It must be free, open source and useful for building with coding agents.

## Licence
The README and the recipe folders are MIT. Each submodule is its authors' work under its own licence. Not affiliated with any company or tool listed.
