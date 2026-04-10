# How to Use Cowork

Cowork is a research preview feature in **Claude Desktop** that brings Claude's agentic capabilities to knowledge workers. It uses the same architecture as Claude Code but is designed for general knowledge work rather than software development.

## Prerequisites

- Claude Desktop app installed
- A paid plan (Pro, Max, Team, or Enterprise)
- Access to the Cowork research preview

## Getting Started

### 1. Open Cowork in Claude Desktop

Cowork lives inside the Claude Desktop app alongside the Chat and Code tabs. Look for the **Cowork** tab in the navigation.

### 2. Use Dispatch

**Dispatch** is the primary interface for Cowork — a persistent conversation where you assign tasks to Claude.

- Click the **Dispatch** button in the left sidebar
- Type a task in natural language (e.g., "Summarize all PDFs in my Downloads folder" or "Create a weekly report spreadsheet")
- Claude autonomously decides how to break down and execute the task

### 3. Assign Tasks from Anywhere

You can assign tasks to Claude from any app using the global keyboard shortcut (configured in settings). This lets you send tasks to Dispatch without switching windows.

## Key Features

### Direct Local File Access
Claude can read from and write to your local files directly — no manual uploads or downloads required.

### Sub-agent Coordination
For complex tasks, Claude automatically breaks the work into smaller pieces and runs parallel workstreams to complete them efficiently.

### Long-Running and Scheduled Tasks
Cowork can handle extended tasks that run over time. You can also create **scheduled tasks** that trigger on-demand or run automatically on a recurring basis.

### Document Creation
Claude can generate professional documents including:
- Excel spreadsheets (with working formulas)
- PowerPoint presentations
- Reports and summaries

### Computer Use
Claude can interact with your computer's interface — clicking, typing, and navigating apps — to complete tasks that require GUI interaction. Enable this in **Settings > Cowork > Computer use**.

## Configuration

### Global Instructions
Set persistent instructions that apply to all Cowork tasks:

1. Open Claude Desktop
2. Go to **Settings > Cowork**
3. Click **Edit** next to "Global instructions"
4. Enter your preferences (e.g., preferred file formats, tone, output locations)

### Keyboard Shortcut
Configure a global shortcut to open Dispatch from any application:

1. Go to **Settings > Cowork**
2. Set your preferred keyboard shortcut under "Global shortcut"

## Tips for Effective Use

- **Be specific** in your task descriptions — include file paths, desired formats, and expected outputs
- **Use Global Instructions** to set standing preferences so you don't repeat yourself
- **Review outputs** before sharing — Cowork operates autonomously, so always verify results
- **Break up ambiguous tasks** — if a task has multiple interpretations, clarify upfront

## Differences from Claude Code

| Feature | Claude Code | Cowork |
|---|---|---|
| Interface | Terminal / CLI | Claude Desktop app |
| Target users | Developers | Knowledge workers |
| Primary use | Coding & engineering | Documents, research, files |
| Access | Any terminal | Claude Desktop only |

## Resources

- [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-cowork)
- [Introducing Cowork blog post](https://claude.com/blog/cowork-research-preview)
- [Cowork product page](https://claude.com/product/cowork)
