# ai-decisions

A skill for [Claude Cowork](https://claude.ai) that captures architectural and development decisions made during AI-assisted coding sessions and syncs them to all major AI agent context files.

## What it does

- Records decisions in a canonical `.ai/decisions/` folder (patterns, tech stack, UI components, conventions, recurring tasks, build rules)
- Syncs automatically to: `CLAUDE.md`, `.kiro/steering/`, `.cursor/rules/`, `.github/copilot-instructions.md`
- Detects decisions proactively during conversations

## Install

In Claude Cowork, go to **Settings > Capabilities > Skills** and install from this repo.

## Usage

Say things like:
- "I decided to use Drizzle ORM"
- "The pattern is functional components only"
- "Remember to always run migrations after schema changes"

Claude will record it and keep all your AI agent files in sync.
