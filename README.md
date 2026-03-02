# claude-hacks — Claude Code Skill

A Claude Code skill that searches for Claude Code productivity hacks, CLAUDE.md recipes, MCP server recommendations, prompt techniques, and workflow patterns, then curates them into an [awesome-list](https://github.com/ChrisAdkin8/claude-code-hacks) style README in a GitHub repo.

Each run appends only net-new items — no duplicates, no regeneration.

---

## Install

```bash
mkdir -p ~/.claude/skills/claude-hacks
cp -r .claude/skills/claude-hacks/ ~/.claude/skills/claude-hacks/
```

## Run

```
/claude-hacks
```

By default writes to `~/claude-code-hacks/`. Pass a custom repo path with `repo:`:

```
/claude-hacks repo:~/my-lists/claude-code-hacks
```

On first run it creates the full awesome-list README structure. Subsequent runs append only new items.

A GitHub repo to push to is required. Set one up once:

```bash
gh repo create claude-code-hacks --public --source=~/claude-code-hacks --push
```

---

## What it searches

9 source categories, processed sequentially:

| # | Source | Signal |
|---|---|---|
| 1 | Reddit (r/ClaudeAI, r/AIdev, r/LocalLLaMA) | Real-world tips practitioners have tested |
| 2 | Hacker News | Show HN posts, high-signal comment threads |
| 3 | X / Twitter (@bcherny, @simonw, @anthropicai) | Undocumented tips from the Claude Code team |
| 4 | GitHub | CLAUDE.md templates, awesome-lists, dotfiles |
| 5 | Anthropic official docs & blog | Authoritative source for documented behaviour |
| 6 | YouTube | Video walkthroughs of specific techniques |
| 7 | Blogs & personal sites | Simon Willison, Dev.to, Medium, Substack |
| 8 | MCP ecosystem | modelcontextprotocol.io, Composio, server registries |
| 9 | Podcasts & video (secondary) | Latent Space, Syntax FM — used to find primary sources |

---

## What it produces

An [awesome-list](https://github.com/ChrisAdkin8/claude-code-hacks) style README with 9 sections:

| Section | Covers |
|---|---|
| Setup & Configuration | Initial setup, model selection, global config |
| CLAUDE.md Recipes | CLAUDE.md patterns, instruction templates, memory configs |
| Prompt Techniques | Prompting strategies, request phrasing, conversation management |
| MCP Servers & Tools | MCP servers that extend Claude Code's capabilities |
| Custom Skills & Commands | Slash commands, SKILL.md files, repeatable workflows |
| Agentic Workflows | Multi-step autonomous tasks, subagent patterns, plan mode |
| IDE & Editor | VS Code, Cursor, JetBrains, keyboard shortcuts |
| CI/CD & Automation | GitHub Actions, headless `claude -p`, scheduled automation |
| Video Tutorials | YouTube walkthroughs and screencasts |

---

## Skill configuration

Defined in `.claude/skills/claude-hacks/SKILL.md`:

| Frontmatter field | Value | Effect |
|---|---|---|
| `name` | `claude-hacks` | Invoked as `/claude-hacks` |
| `disable-model-invocation` | `true` | Only runs when you explicitly call `/claude-hacks` |
| `allowed-tools` | `WebSearch, WebFetch, Bash, Read, Write` | Granted without per-use approval |
| `model` | `claude-opus-4-6` | Uses Opus for higher-quality curation |
| `argument-hint` | `[repo:~/path/to/repo, optional]` | Shown in autocomplete |

---

## Output repo

The curated hacks list lives at **[ChrisAdkin8/claude-code-hacks](https://github.com/ChrisAdkin8/claude-code-hacks)**.

---

## Repository structure

```
claude-hacks-skill/
├── README.md
└── .claude/
    └── skills/
        └── claude-hacks/
            ├── SKILL.md        # Main skill — Claude reads this
            ├── sources.md      # Source catalogue with search strategies
            └── template.md     # Initial README template for first run
```
