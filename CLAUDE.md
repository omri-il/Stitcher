# Stitcher — Claude Code + Google Stitch Integration

**Mission:** Talk to Claude Code with natural language → Claude designs and builds production-ready UIs via Google Stitch.

## What This Project Does

**Stitch** (stitch.withgoogle.com) is Google's AI "vibe design" tool — you describe a UI in words and it generates polished HTML/CSS screens.

**Stitcher** connects Claude Code to Stitch via MCP so you can:
- Give Claude a prompt → it creates a design in Stitch for you
- Export that design as HTML/CSS → Claude builds the full working code
- Generate a `DESIGN.md` file → keeps designs consistent across screens

## Folder Structure

```
Stitcher/
├── designs/     # Stitch HTML/CSS exports go here
├── output/      # Claude-built code from those designs goes here
└── CLAUDE.md    # This file
```

## Available Stitch Skills (installed globally)

Use these slash commands from anywhere in Claude Code:

| Command | What it does |
|---|---|
| `/stitch-design` | Generate a UI screen in Stitch from your description |
| `/stitch-loop` | Generate multiple connected screens for a full app |
| `/design-md` | Analyze a Stitch project and write a DESIGN.md |
| `/enhance-prompt` | Improve a vague UI description into a Stitch-optimized prompt |
| `/react-components` | Convert Stitch HTML export into React components |

## Workflows

### Workflow A: Idea → Design → Code

1. Tell Claude: _"Design a dashboard for tracking student progress in Hebrew"_
2. Claude uses `/enhance-prompt` to refine the prompt
3. Claude calls Stitch MCP → creates the design at stitch.withgoogle.com
4. Export HTML/CSS from Stitch → save to `designs/`
5. Tell Claude: _"Build this into a working React app"_
6. Claude uses `/react-components` → outputs to `output/`

### Workflow B: Existing Stitch Project → DESIGN.md

1. Export your Stitch screens to `designs/`
2. Tell Claude: _"Generate a DESIGN.md from these screens"_
3. Claude runs `/design-md` → creates a design system doc
4. Use DESIGN.md in future prompts for consistent look and feel

### Workflow C: Quick Site

1. Tell Claude: _"Build me a landing page for [X]"_
2. Claude uses `/stitch-loop` to generate all screens at once
3. Claude exports and builds the full site in `output/`

## MCP Setup (already configured)

Stitch MCP is added to your Claude Code user config via:
```bash
claude mcp add stitch -s user -- npx @_davideast/stitch-mcp proxy
```

Authentication uses your Google account (OAuth) — no API key needed.

## GitHub

https://github.com/omri-il/Stitcher
