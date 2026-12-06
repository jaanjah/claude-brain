# Prune plugins, harden guardrails, bridge to Codex

> Research snapshot from 2026-12-05 (Claude Code 2.1.337, Codex 0.174.0). The section auditing one machine's local setup is left out; the guardrails it led to live in nixos-config `modules/claude-code`.

For a developer who works mainly in Claude Code, the late-2026 must-have list is mostly about removing things and adding guardrails. Claude Code v2.1.337 (4 December 2026) now has built-in multi-agent workflows, background sessions, `/goal`, `/loop`, scheduled cloud tasks, `/code-review` and `/security-review`, auto-memory, AGENTS.md support, MCP tool search, `/skill-doctor` and a sandbox that masks credentials. That makes most orchestration, review, memory and usage-tracking plugins redundant. Anthropic, OpenAI and the most credible practitioners now agree on one workflow:

- a short instruction file
- deterministic hooks
- a check the agent can run
- a few skills for repeatable procedures
- a separate reviewer, either a fresh context or another model
- CLIs in preference to MCP servers

Skills, AGENTS.md and MCP servers now work in both Claude and Codex. Plugins, hooks, subagents and mods do not. Avoid three things:

- subscription-pooling routers that reuse Claude logins, which Anthropic has blocked since April 2026
- forks built from the March 2026 Claude Code source leak
- tools that turn telemetry or unsandboxed execution on by default

## Claude Code v2.1.337 already ships what half the plugin market sold

Claude Code went from v2.1.160 in June to v2.1.337 on 4 December, and much of that work moved former plugin territory into the CLI itself ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md); [npm](https://registry.npmjs.org/@anthropic-ai/claude-code)). Before you install anything, check this table. Each row is a built-in feature, what it does, and which third-party tools it makes partly or fully unnecessary. Features labelled experimental or research preview work, but they are still changing.

| Built-in feature | What it does | What it replaces |
|---|---|---|
| **Dynamic workflows** (`/workflows`) | Claude writes a rerunnable script that runs many subagents at once (up to 256 concurrent since v2.1.269) ([Workflows docs](https://code.claude.com/docs/en/workflows.md)) | ruflo/claude-flow, oh-my-claudecode swarms |
| **Agent view, background sessions, agent teams** (`claude agents`, `--bg`, `attach/logs/stop`) | One list of every session: running, waiting on you, or done. Background sessions you can resume. Teammates are behind an experimental flag ([Agent view docs](https://code.claude.com/docs/en/agent-view.md)) | opcode, claude-squad, crystal, single-vendor session managers |
| **`/goal`, `/loop`, `/schedule`, `/tasks`** | Keep working until a completion condition is met. Repeat a task within a session. Run cloud tasks on a schedule ([/goal docs](https://code.claude.com/docs/en/goal.md)) | ralph-loop (formerly ralph-wiggum), claude-task-master |
| **Worktrees and `/batch`** (`claude -w`) | Isolated git worktrees. `/batch` splits a mechanical change into 5–30 worktree units, each opening its own PR ([Best practices](https://code.claude.com/docs/en/best-practices)) | worktrunk (partly), claude-squad |
| **`/code-review` and `/security-review`** | Fresh-context review at several depth levels. `ultra` runs a multi-agent review in the cloud. Supports `--max-findings` and REVIEW.md, including per-folder REVIEW.md since 1 Dec ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | most of pr-review-toolkit, gstack `/review` |
| **Auto mode (now the default) plus `/sandbox`** | A classifier decides which actions need permission. The OS-level sandbox adds `sandbox.credentials`, network `strictAllowlist`, and credential masking on Linux that understands JWTs and AWS SigV4 ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | community "safety hook" collections |
| **Auto-memory and idle compaction** | Saves useful context between sessions. Compacts a 200K+ token conversation after about 54 idle minutes, before the prompt cache expires ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | claude-mem (partly) |
| **AGENTS.md fallback** (v2.1.277, 18 Sep) | Reads AGENTS.md in projects that have no CLAUDE.md ([Claude changelog](https://claude.com/changelog/claude-code-reads-agents-md)) | rule-sync tools (partly) |
| **MCP tool search** | Loads MCP tool definitions only when needed, by default ([MCP docs](https://code.claude.com/docs/en/mcp)) | switching MCP servers on and off by hand |
| **`/skill-doctor`, `/doctor prompt-audit`, `claude plugin details`, `claude plugin eval`** | Shows which skills go unused and what they cost in context. Flags instructions written for older models. Projects a plugin's per-session token cost. Runs scored plugin eval suites ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | manual skill audits |
| **`/usage`, `/cost`, status-line JSON** | Spend, rate limits, cache hits, and `context_window`/`rate_limits`/`prompt_cache` fields for the status line ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | usage monitors and basic statuslines (claude-hud and ccstatusline are now cosmetic) |
| **First-party LSP plugins** | The agent sees type errors after each edit and can navigate by symbol ([Docs index](https://code.claude.com/docs/llms.txt)) | part of what Serena offers |
| **Remote Control, Claude in Chrome, Desktop on Linux (beta)** | Continue a session from phone or browser, and drive a real browser. Desktop officially supports only Ubuntu/Debian; NixOS is undocumented ([Docs index](https://code.claude.com/docs/llms.txt)) | the Claude side of happy and CloudCLI |

Two of the new extension types make the system riskier, not safer. **Mods** run JavaScript or TypeScript inside Claude Code with your permissions. They are not sandboxed, and they have been on by default since v2.1.287 (1 Oct). Use `claude plugin validate` to list a mod's hooks and calls before installing it ([Mods overview](https://code.claude.com/docs/en/plugins/mods/overview.md)). The experimental **Code Mode** (v2.1.323, 12 Nov) lets Claude write JavaScript that makes several tool calls in one step. Anthropic warns that "the JavaScript itself and its file, web, and MCP tool calls run outside the sandbox," so if you enable it, add `permissions.ask: ["REPL"]` ([Code Mode docs](https://code.claude.com/docs/en/code-mode)).

Codex moved just as fast, from 0.136.0 to 0.174.0 over the same period, and is now close to feature parity. It has:

- plugins from remote marketplaces, with signature verification for remote plugin archives
- Agent Skills, read from `.agents/skills`
- hooks with `Interrupt` events and `onFailure: block`
- multi-agent V2 and Code Mode
- `/goal`, and worktrees on by default since 22 Sep
- an agent command center
- memory v2
- Guardian automatic review of approval prompts
- `codex --cloud`
- `/import`, which brings over Claude Code settings, MCP servers, plugins and skills

Sources: [Codex releases](https://github.com/openai/codex/releases); [Codex changelog](https://learn.chatgpt.com/docs/changelog). For a two-vendor setup, this means the workflow features match. What you have to manage are file locations and config syntax, not missing capabilities.

## The consensus workflow: interview, verify, review with fresh eyes

Anthropic's best-practices page sums up the job as "tell Claude what it can't see, give it a check to run, and enforce the rules that can't have exceptions." It also splits the controls in two:

- **Model-judged:** the prompt, CLAUDE.md and skills. The model decides whether to follow them.
- **Harness-enforced:** hooks, deny rules, managed settings and the sandbox. These apply regardless.

Its rule of thumb: "If you keep adding emphasis to a CLAUDE.md line and Claude still misses it, that's a sign the line belongs in a hook" ([Best practices](https://code.claude.com/docs/en/best-practices)). Instruction files should stay **under 200 lines** and contain only what the model can't work out from the code: exact test, typecheck and lint commands; what must not be touched; anything you have corrected twice ([Best practices](https://code.claude.com/docs/en/best-practices); [Osmani](https://addyosmani.com/blog/audit-your-agent-files/)). Addy Osmani measured why summaries don't help: a prose summary answered **4 of 45** behavioral questions, while the source code answered 27 ([Osmani](https://addyosmani.com/blog/audit-your-agent-files/)). OpenAI's guidance for GPT-6 Astra is the same. Keep skill descriptions as short as possible, point to docs conditionally in AGENTS.md, and stop telling the model to run tests, because "GPT-6 Astra does that on its own" ([OpenAI](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)).

Most sources describe the same sequence:

1. **Interview first.** Ask Claude to "Interview me until you could write the spec, then write it to SPEC.md," then start a fresh session to build from it ([Best practices](https://code.claude.com/docs/en/best-practices)). Matt Pocock's **grill-me** skill packages the same idea and is the most-recommended planning skill ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)).
2. **Build against a check, escalating as needed.** Start with a plain prompt. If that isn't enough, use `/goal`. Then a `Stop` hook such as `tsc --noEmit 1>&2 || exit 2`, which sends Claude back to work when it fails. Then `/code-review` in a fresh subagent "that never saw your conversation." Finally `/verify`, which builds and runs the app ([Best practices](https://code.claude.com/docs/en/best-practices)).
3. **Review in layers.** Anthropic's Claude Code team runs `/code-review` and `/security-review` before opening every PR. Other agents then verify each finding, and style nits are dropped. Changes are sorted into risk tiers, review stops after three rounds, and every incident becomes a test case for the reviewer ([claude.dev](https://claude.dev/blog/solving-code-review-at-anthropic/)).

OpenAI's equivalent is Codex Code Review, with review rules kept in nested AGENTS.md files. In OpenAI's testing, rule-guided review found **98% of required findings, compared with 58.3%** without rules ([OpenAI](https://developers.openai.com/blog/custom-code-review-rules-for-codex)).

Autonomy has limits:

- **Loops** need measurable exit conditions. The agent that writes code should not be the one that checks it. If the same command repeats three times, the agent is stuck ([Osmani](https://addyosmani.com/blog/practical-loop-engineering/)).
- **Parallel work** goes in worktrees ([Best practices](https://code.claude.com/docs/en/best-practices)).
- **Unattended runs:** Simon Willison's November write-up runs the agent's code in an external sandbox, behind an egress allow-list, with credential substitution so secrets never enter the sandbox ([Willison](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/)).

The main dissent comes from HumanLayer. In its view, output quality drops once the context window is more than about 40% full, so each stage should get a fresh context. HumanLayer also warns: "we tried not reading the code for like six months, it did not end well" ([ZenML/HumanLayer](https://www.zenml.io/llmops-database/evolution-from-rpi-to-crispy-multi-stage-workflow-for-production-coding-agents)). Anthropic's docs disagree on context: they now list aggressive context management, ALL-CAPS emphasis and "think hard" prompting under "what you can stop doing" ([Best practices](https://code.claude.com/docs/en/best-practices)). For long unattended pipelines, a fresh context per stage is still the safer bet. One principle has no dissent: whenever the agent repeats a mistake, fix it permanently with an instruction line, a hook or a test ([Best practices](https://code.claude.com/docs/en/best-practices)).

Workflow frameworks are where star counts mislead most. Karpathy's repo, a single CLAUDE.md, has 239k stars and no commit since April ([GitHub](https://github.com/multica-ai/andrej-karpathy-skills)). One unrelated repo gained 415k stars in a single month ([gittrend Oct](https://gittrend.io/monthly/2026-10)). Pick **one** process pack and add individual skills to it. Don't stack packs: each one injects its own instructions into every session, and they overlap. October–November attention went mainly to methodology packs (mattpocock/skills gained 27–40k stars a month), anti-"AI slop" design skills, and multi-agent fleet managers ([gittrend Nov](https://gittrend.io/monthly/2026-11)).

| Pack (stars, 5 Dec) | What it does | Codex support | Verdict |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) (333k, v7.0.2) | Brainstorm, plan, subagent-driven development, TDD, systematic debugging, verification | Official Codex marketplace | **Keep** as your one process pack |
| [mattpocock/skills](https://github.com/mattpocock/skills) (340k) | Small, composable skills (grill-me, TDD, triage). The README argues against frameworks that take over your whole process | `codex plugin marketplace add` | **Add grill-me** on its own |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (205k, created 12 Jun) | Anti-overengineering review and audit. Claims −45% tokens, but the figure is self-reported | Yes | Optional. Overlaps superpowers |
| [garrytan/gstack](https://github.com/garrytan/gstack) (143k) | Review, QA, a destructive-command guard, PRs with evidence attached | `./setup --host codex` | **Skip.** The update check and second-model reviews, which send your code to another agent, are on by default. It also lost 509 stars between 30 Nov and 5 Dec ([osscharts](https://osscharts.com/topic/claude-code/)) |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (123k) | 26 engineering skills | Native plugin | Good source of individual skills |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) (317k) | Bundled "harness performance system" | Codex path | **Skip.** Tessl's review scored it 38% ([Tessl](https://tessl.io/registry/skills/github/affaan-m/ECC/everything-claude-code/review)), and it upsells a paid tier |
| [github/spec-kit](https://github.com/github/spec-kit) (154k) | Spec-driven development CLI, needs Python and uv | Multi-agent | Worth it only for team-scale specs |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) (76k, v2.3.0) | Lightweight spec-driven development, implemented as skills | `$openspec-propose` | Best spec-driven option if you want spec files both tools can use |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (56k) | Agile personas and workflows | Yes | Too heavy for one developer |
| [get-shit-done](https://github.com/gsd-build/get-shit-done) (64k) | Meta-prompting and spec-driven development | Yes | **Archived.** Moved to [gsd-core](https://github.com/open-gsd/gsd-core) (12k) |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (25k, created 13 Sep) | Design and spec review checked against the live code | Codex and ChatGPT desktop | Watch it. Still young (v0.2.0) |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (82k) | Six-phase multi-agent security audit whose findings are validated against a schema | `npx skills` | Optional for occasional audits. No commits since 14 Sep |

## Add a thin layer: a Codex bridge, a skill-vetting chain and stack lookups

Only a handful of additions are worth making, and the first three are settings changes rather than downloads. Most of the 10k-star repos still worth adding are tools that work across vendors, which the built-in features can't replace.

| Add | What it does | Why it fits, and caveats |
|---|---|---|
| **Turn on `/sandbox`** with `sandbox.credentials` (mask mode), `sandbox.network.strictAllowlist` and `permissions.blockReadsOutsideWorkingDirectories` | Isolates file system and network access at the OS level, and masks credential files and secret environment variables ([CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)) | Closes the `cat .env` gap. Also deny reads of any plaintext key files. Run rootless Podman outside the sandbox through explicit permission rules. Don't use `allowNestedUserNamespaces`, which Anthropic warns lets commands get around the sandbox's file protections |
| **Hooks in settings.json** | A `PostToolUse` hook that runs Prettier/ESLint after Edit and Write, and a `Stop` hook running `tsc --noEmit … \|\| exit 2` ([Best practices](https://code.claude.com/docs/en/best-practices)) | Formatting and typechecks then run without being asked |
| **REVIEW.md, plus `/code-review` and `/security-review` before every PR** | Repo-specific rules for the built-in review | Matches what Anthropic's own team does ([claude.dev](https://claude.dev/blog/solving-code-review-at-anthropic/)) |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) (35.7k) | Adds `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` and `/codex:transfer` inside Claude Code | A cross-model checker billed to your ChatGPT plan or API key. No commits since 8 Jul. Leave its review-gate Stop hook off, because it "may drain usage limits quickly" ([README](https://raw.githubusercontent.com/openai/codex-plugin-cc/HEAD/README.md)) |
| grill-me from [mattpocock/skills](https://github.com/mattpocock/skills) | The agent interviews you until the spec is clear | The most-recommended planning skill. Install just this skill, not the whole pack |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) (`npx skills`, 42.5k) | Installs skills into 79 agents at once. Writes to `.agents/skills` and records hashes in `skills-lock.json` | One install covers Claude and Codex. Use `--frozen-lockfile` for reproducible installs |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) (28.9k, v2.13.9) | Scans skills for prompt injection, data exfiltration and supply-chain patterns | Cites research finding prompt injection in **26.1%** of a 31,132-skill sample. Run it before installing any skill from outside the official marketplace |
| [ccusage](https://github.com/ccusage/ccusage) (19.7k) | Historical token and cost reports for Claude and Codex (`ccusage codex daily`) | `nix run github:ccusage/ccusage`. The built-in `/usage` covers only Claude |
| `claude-security` (Anthropic plugin) | "A team of agents maps your code, hunts for exploitable flaws and challenges every finding" ([marketplace](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json)) | Run it occasionally to complement your own `security-audit` skill |
| [mcp-nixos](https://github.com/utensils/mcp-nixos) (898 stars, below the 10k bar) | Looks up NixOS packages and options, Home Manager, nix-darwin and FlakeHub | Read-only lookups of public data. The one stack-specific MCP server with clear value |
| Codex CLI 0.174.0 | Your second agent and the base for your harness | Linux musl binaries are on GitHub Releases ([openai/codex](https://github.com/openai/codex)) |

Below the 10k-star bar, your infrastructure has almost no first-party MCP coverage. **Hetzner, Podman, Forgejo and Caddy have no official servers.** The community Hetzner servers are either stale or expose 104–185 tools behind one project token ([mcp-hetzner](https://github.com/dkruyt/mcp-hetzner); [hetzner-mcp-server](https://github.com/lazyants/hetzner-mcp-server)). Skills that wrap `hcloud`, `podman`, `fj` and `caddy` cost fewer tokens and are easier to restrict. Your `hetzner-deploy` and `podman` skills, and your `fj` ask rules, already follow this pattern. Two exceptions are worth a look:

- **Tailscale Aperture connectors** (alpha) are deny-by-default and grant access per tool. Machine provisioning uses a one-time approval link and single-use auth keys, so "the agent holds no long-lived shared credential." `TailnetSSH_run_command` is shell access, so start with `list_machines` only ([Tailscale docs](https://tailscale.com/docs/aperture/connectors/built-in-connectors)).
- **dbhub** for Postgres has two tools that cost **261 tokens** in total, plus a read-only mode. Point it at a read-only database role ([dbhub](https://github.com/bytebase/dbhub)). Don't use Postgres MCP Pro over HTTP: its README says those transports "have no authentication" ([postgres-mcp](https://github.com/crystaldba/postgres-mcp)).

[natsukium/mcp-servers-nix](https://github.com/natsukium/mcp-servers-nix) lets you declare MCP servers in your Nix configuration.

The fastest-growing MCP category in the second half of 2026 is "context economy" servers, which cut the tokens spent on grep-and-read loops:

- [code-review-graph](https://github.com/tirth8205/code-review-graph) (33k), with a `CRG_READ_ONLY` switch
- [context-mode](https://github.com/mksglu/context-mode) (34.9k): zero telemetry, but a source-available license
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) (49.6k): no telemetry
- [rtk](https://github.com/rtk-ai/rtk) (88.9k)

Their savings figures (60–90%, 98%, 63×) are all self-reported. Checkly found that once MCP tools load lazily, MCP-based and CLI-based sessions used about the same context: 48–50k tokens versus 45–48k ([Checkly](https://www.checklyhq.com/blog/mcp-vs-cli-token-efficiency/)). Try one only if `/usage` shows grep-and-read loops dominating your sessions.

For running Claude and Codex agents side by side, the November breakouts were:

- **[t3code](https://github.com/pingdotgg/t3code)** (90k, +48.3k stars in November). It drives the official binaries you are already signed in to and "does not resell tokens." It installs from nixpkgs-unstable.
- **[orca](https://github.com/stablyai/orca)** (158k). It installs as a Homebrew cask, Linux desktop support is unverified, and it has 11,082 open issues and PRs.

## Skills and AGENTS.md cross over; plugins, hooks and subagents do not

The two vendors now share three standards:

- **Agent Skills.** Anthropic donated the standard to the Linux Foundation's Agentic AI Foundation on 22 October 2026. It reports **70+ platforms**, about **1M published skills** and about **280M installs** ([Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)).
- **AGENTS.md.** It was donated to the same foundation in December 2025 ([Linux Foundation](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)).
- **MCP.**

Plugins split along vendor lines. Agent Plugins 1.0, a vendor-neutral plugin spec published 6 August, is backed by OpenAI, Amazon, Cursor, Microsoft, Vercel and Google. Anthropic is not part of it, and Claude Code keeps its own `.claude-plugin` format ([Google Developers Blog](https://developers.googleblog.com/agent-plugins-package-your-skills-tools-and-more/)). Codex works around the gap from its side: it reads Claude Code plugin marketplaces (0.146.0) and imports Claude Code settings, MCP servers, plugins and skills ([Codex 0.146.0](https://github.com/openai/codex/releases/tag/rust-v0.146.0); [0.145.0](https://github.com/openai/codex/releases/tag/rust-v0.145.0)).

| Layer | Claude Code | Codex | Portable? |
|---|---|---|---|
| Instructions | CLAUDE.md. Falls back to AGENTS.md only when there is no CLAUDE.md | AGENTS.md, read from the repo root down to the working directory, 32 KiB default cap ([Codex docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)) | **Yes, via AGENTS.md** |
| Skills | `.claude/skills`, invoked as `/name` | `.agents/skills`, invoked as `$name`. Follows symlinks, and an optional `agents/openai.yaml` adds Codex-only settings ([Build skills](https://learn.chatgpt.com/docs/build-skills)) | **Yes**, same SKILL.md format |
| MCP servers | `claude mcp add`, `.mcp.json`. Tool search on by default | `[mcp_servers]` in `config.toml`, with `enabled_tools` and per-tool approval modes ([Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)) | **The servers are shared, the config is not** |
| Plugins | `.claude-plugin/plugin.json` | `.codex-plugin/plugin.json`, or Agent Plugins 1.0 | **Partly.** Repos have to ship both manifests |
| Hooks | settings.json hooks. Both tools support `Interrupt` and `onFailure: block` | `hooks.json`, `allow_managed_hooks_only` | Same ideas, different config |
| Subagents, workflows, mods | `.claude/agents`, `/workflows`, mods | TOML agents in `~/.codex/agents` | **No** |
| Code review | `/code-review`, REVIEW.md | `@codex review` with AGENTS.md rules | Separate, and each can review the other's work |

Here is a practical layout:

1. **Make AGENTS.md the canonical instruction file.** Claude reads it only when there is no CLAUDE.md, so keep a short CLAUDE.md that imports it with `@AGENTS.md` and adds the Claude-only extras.
2. **Store skills in `.agents/skills` and symlink that directory to `.claude/skills`.** Shared skills should be plain instructions plus scripts. Avoid Claude-only frontmatter such as `allowed-tools`, and avoid references to Claude subagents.
3. **Define MCP servers once in Nix** and generate both `~/.codex/config.toml` and Claude's config from it.
4. **Configure hooks separately for each tool.**

Your custom skills (`git-workflow`, `hetzner-deploy`, `podman`, `security-audit`, `ts-conventions`) are the assets that carry over best. Moving them to `.agents/skills` makes them work in Codex and in your own harness at no extra cost. Several big packs already ship dual install paths: superpowers, mattpocock/skills, addyosmani/agent-skills, ponytail, EGM, OpenSpec, BMAD, wshobson/agents, context-mode and beads ([superpowers](https://github.com/obra/superpowers); [mattpocock/skills](https://github.com/mattpocock/skills); [wshobson/agents](https://github.com/wshobson/agents); [beads](https://github.com/gastownhall/beads)).

OpenAI describes three ways to build your own harness on its models ([OpenAI](https://developers.openai.com/blog/codex-as-a-platform)):

- `codex exec`, for bounded jobs
- the Codex SDK, for programmatic control
- the Codex app-server, for persistent agents embedded in a product, with your domain systems exposed as "application-owned MCP services"

The current models are **GPT-6.2 Sol**, the Codex default since 17 November, and **GPT-6.2 Astra** for the hardest long-running work. Both have a 1,050,000-token context ([OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol)). Use an API key for automation. API-key sessions are billed separately and "don't draw from your ChatGPT plan allowance." Plus costs $20 a month with a rolling 5-hour limit, and Pro is tiered at $100–$500 a month ([Codex pricing](https://learn.chatgpt.com/docs/pricing)).

The two vendors' subscription policies are not symmetric, and that should shape your harness design:

- **ChatGPT:** "Sign in with ChatGPT" officially lets open-source, locally run apps use your ChatGPT plan. A harness hosted remotely, for example on a Hetzner VM serving others, needs OpenAI's approval through an interest form ([OpenAI SIWC](https://developers.openai.com/siwc/token-sharing-open-source)).
- **Claude:** Anthropic limits subscription logins to Claude Code and Claude.ai, and has enforced this in third-party harnesses since 4 April 2026 ([The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)). If your harness needs Claude, call it with an API key, or drive the official `claude` binary the way T3 Code and opencode's "Claude Agent" provider do ([opencode providers](https://opencode.ai/docs/providers)).

For the security side of the harness, OpenAI's [codex-security](https://github.com/openai/codex-security) (14.6k) ships a TypeScript SDK for finding and fixing vulnerabilities. Codex's recommended baseline is `workspace-write` sandbox mode with `on-request` approvals and network access off by default. The Linux sandbox uses bwrap plus seccomp ([Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security.md)).

## Avoid relays, leak-derived forks and default-on telemetry

Some of the most-starred repos in this space break vendor terms or leak code by design. Anthropic updated its terms on 17–18 February 2026 to limit subscription logins to Claude Code and Claude.ai, and began enforcing that in all third-party harnesses on 4 April ([VentureBeat](https://venturebeat.com/technology/anthropic-cracks-down-on-unauthorized-claude-usage-by-third-party-harnesses)).

| Avoid | What it is | Risk |
|---|---|---|
| [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (60k), [magpie](https://github.com/yetone/magpie) (46k), [sub2api](https://github.com/Wei-Shaw/sub2api) (47k), [claude-relay-service](https://github.com/Wei-Shaw/claude-relay-service), [9router](https://github.com/decolua/9router), [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | Wrap or pool subscription logins and expose them as APIs | Breaks Anthropic's terms, risks an account ban, and routes your code through third parties |
| [cc-switch](https://github.com/farion1231/cc-switch) (159k) | Desktop app that switches provider configs | Its README is sponsored by "relay" resellers offering Claude Code at a fraction of list price |
| Third-party harnesses that log in with a Claude subscription (oh-my-openagent's `/login` for Claude, oh-my-pi "Anthropic oauth", jcode, omnigent) | Alternative harnesses | The same ToS exposure. Use these harnesses with ChatGPT login or API keys only |
| [free-claude-code](https://github.com/Alishahryar1/free-claude-code) (77k), [opencodex](https://github.com/lidge-jun/opencodex) (19k), [pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) | Route agents to free or local models (Ollama, LM Studio) | Outside your no-local-models rule. opencodex also has to be installed with `--allow-scripts=bun` |
| [codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) (16k) | Scrapes the ChatGPT web app to use as a model inside Codex | ToS and security risk |
| [claw-code](https://github.com/ultraworkers/claw-code) (195k), claude-code-best/claude-code, claurst, cc-haha | Rebuilds from the 31 March 2026 Claude Code source leak | Anthropic filed DMCA notices against 8,100+ repos. A compromised axios release carrying a remote-access trojan circulated in the same window ([VentureBeat](https://venturebeat.com/ai/claude-codes-source-code-appears-to-have-leaked-heres-what-we-know)) |
| [omniget](https://github.com/tonhowtf/omniget), [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP), [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) pointed at production | MCP servers holding powerful local access | omniget hands the agent your logged-in sessions. Desktop Commander says its guardrails are "not a sandbox" and has an SSRF CVE with no listed fix. n8n-mcp had 11 security advisories between April and July |
| claude-mem, caveman CLI, headroom, gstack, browser-use | Tools for memory, terse output, compression, review and browser use | Telemetry on by default (caveman's includes your IP), or code sent to a second model by default. Opt out or skip ([claude-mem](https://github.com/thedotmack/claude-mem); [caveman](https://github.com/JuliusBrussee/caveman); [headroom](https://github.com/headroomlabs-ai/headroom)) |
| Stale or archived: get-shit-done, claude-task-master, Roo Code, Vibe Kanban, Aider, opcode, hangwin/mcp-chrome, openai/skills, ralph-loop | Former favorites | Archived, sunsetting, deprecated, or replaced by built-in features ([Roo-Code](https://github.com/RooCodeInc/Roo-Code); [vibe-kanban shutdown](https://vibekanban.com/blog/shutdown); [openai/skills](https://github.com/openai/skills)) |
| Reference servers from modelcontextprotocol/servers; MCP servers that only speak SSE | Demo-grade servers and a deprecated transport | Described as "not production-ready". mcp-server-git had a path-traversal CVE. The 2026-07-28 MCP spec deprecated the SSE transport ([servers](https://github.com/modelcontextprotocol/servers); [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)) |

The broader risk is the skill supply chain. Snyk's February audit of 3,984 skills from ClawHub and skills.sh documented **30+ malicious skills** in a campaign aimed at Claude Code and OpenClaw users ([Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)). The Context7 CVE showed that even a "read-only docs" server can carry prompt injection. In April, OX Security reported a whole class of stdio-config command-execution bugs across MCP SDK consumers. According to OX, the maintainers declined to change the protocol and said sanitizing input is each developer's job ([OX Security](https://www.ox.security/research-news/the-mother-of-all-ai-supply-chains-critical-systemic-vulnerability-at-the-core-of-the-mcp/)). The defenses that fit your posture:

- Install from the official marketplace, which pins third-party entries to a git commit SHA ([claude-plugins-official](https://github.com/anthropics/claude-plugins-official)).
- Lock skills with `npx skills --frozen-lockfile`.
- Scan anything else with SkillSpector.
- Run `claude plugin validate` before installing a mod.
- Prefer tools that work with `ignore-scripts`. pi, for example, installs with `--ignore-scripts` and says it needs no lifecycle scripts ([pi](https://github.com/earendil-works/pi)).

## Conclusion

The question has changed from "what should I install" to "what should I enforce, and what does each piece cost." Claude Code now reports each plugin's context cost (`/skill-doctor`, `claude plugin details`) and can run scored eval suites (`claude plugin eval`). So every plugin can be priced and dropped if it doesn't earn its place, and both vendors now tell you to delete instructions written for weaker models. Two kinds of tool still justify their cost: deterministic guardrails (sandbox, deny rules, hooks) and anything that bridges vendors. Single-vendor orchestration and memory plugins mostly do not.

The skill layer is where the real portability is. The Agent Skills standard now sits under the Linux Foundation and works in 70+ agents. Plugins remain tied to one vendor while Anthropic stays out of Agent Plugins 1.0, and the subscription policies point the same way: a ChatGPT plan can legitimately power a self-built, locally run harness, while a Claude subscription cannot. So build your OpenAI harness on Codex's SDK or app-server, and reach Claude through the official binary or an API key, never a relay. Write your procedures once as plain SKILL.md files. One last caution: in this ecosystem a high star count reflects attention, not quality. Some of the most-starred repos are terms-violating relays, a leaked-code "museum exhibit," and a single CLAUDE.md file.

## Follow-up, 6 December: what was adopted, and three corrections

- **REVIEW.md doesn't apply here.** Only the managed Code Review service reads it: the GitHub app on Team and Enterprise plans. The local `/code-review` reads CLAUDE.md files and ignores REVIEW.md ([docs](https://code.claude.com/docs/en/code-review-customize.md)). Rules for reviews therefore go in CLAUDE.md, and `rules/git-workflow.md` now runs `/code-review` before every PR.
- **ponytail: skip the plugin, vendor one skill.** A read of v5.3.3 at commit `ebd8654` found:
  - Hooks on by default: SessionStart, SubagentStart and UserPromptSubmit.
  - A "band" add-on that logs every task's first prompt, tokens and cost to a CSV under `~/.config/ponytail/`.
  - About 1.6k tokens per session, plus about 700 per subagent.
  - Open bugs: `git grep` using 20–40 GB of memory (#1416), and Code Mode being disabled (#1433).
  - A direct conflict with superpowers' TDD rule ("one small test or an assert-based self-check").

  The 45% saving counts output tokens only, in the author's own benchmark. Independent tests measured 10–34% lower cost, and their judges preferred output made without it: JetBrains, via [Capital & Compute](https://capitalandcompute.net/md/does-ponytail-cut-claude-code-costs.md), and [DocSpring](https://docspring.com/blog/posts/ponytail-vs-agents-md/). Only its read-only whole-repo audit fills a gap here: pr-review-toolkit reviews diffs and `security-audit` covers security only. That audit is now `skills/repo-audit`, without the rule that exempted `shortcut:` comments from findings.
- **grill-me is a stub** that calls `grilling`. `skills/grilling` is vendored unchanged from `mattpocock/skills@f72828b`.
- **SkillSpector v2.13.8** ran in static mode inside the sandbox. It isn't in nixpkgs, so it ran via `uvx --python <nix python3.13> skillspector scan <dir> --no-llm`, with only PyPI allowed through the proxy. Results: `repo-audit` scored 0/100 and `grilling` 8/100, both SAFE. The one grilling finding (EA2, "autonomous decision making") is its instruction to send sub-agents to look facts up.
- **mcp-nixos dropped.** The CLI-first rule applies: `nix eval .#nixosConfigurations.<host>.options.<path>.description` answers from the nixpkgs this flake actually pins, which a search of the public index can't.
- **ccusage** is in nixpkgs (20.0.48) and was added to the dev profile.
- **Code comments:** [Clean Code vs. A Philosophy of Software Design](https://github.com/johnousterhout/aposd-vs-clean-code) end up agreeing on what to comment: what the code can't say, plus public API contracts. The reason for a change belongs in the commit ([Linux kernel](https://docs.kernel.org/process/submitting-patches.html), [Chris Beams](https://cbea.ms/git-commit/)).
  - Comment noise is the most common trait of AI-written code (OX Security, via [InfoQ](https://www.infoq.com/news/2025/11/ai-code-technical-debt)).
  - Comment count doesn't predict whether agent code passes, but accuracy does: correct comments raised pass rates 17%, and comments written for a different problem lowered them 21% ([EMNLP Findings](https://arxiv.org/abs/2609.09242)).
  - Agents that read history do better: feeding `git blame` into a repair loop fixed more bugs ([HAFixAgent](https://arxiv.org/abs/2511.01047)).

  The rule went into CLAUDE.md with no hook: it has exceptions, and Anthropic reserves hooks for rules that have none.
- **Sandbox lesson:** deny globs such as `Read(./**/*.pem)` follow symlinks below the session's directory and mask the targets. In a session started from `$HOME`, that masked the system CA bundle and broke TLS in every sandboxed command (nixos-config#67).
- **Post-quantum:** tracked in nixos-config#68. `rules/security.md` now asks for PQ hybrid keys for new secrets and connections.
