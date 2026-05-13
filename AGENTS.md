# AGENTS

This file is for AI agents (Hermes, Claude Code, Codex) working in this project.

## Project Overview

This is the Oh My Hermes starter project for **laypen-netizen/myapps**.
Managed via the autonomous CTO loop.

TODO: Describe what this project does, who it is for, and what problem it solves.

## Build Commands

```bash
npm install
npm run dev
npm run build
npm run typecheck
```

## Oh My Hermes

This project uses [Oh My Hermes](https://github.com/salomondiei08/oh-my-hermes) —
23 skills, 6 agents, 5 workflows loaded at `~/.hermes/`.

Available agents: `cto`, `pm`, `dev`, `qa`, `ops`, `sec-agent`
Cron: hourly issue triage · daily status report (9am) · weekly security assessment (Mon 9am)

## Architecture

TODO: Describe data flow and service ownership.

## Security Baseline

- Validate all input server-side
- Never trust client-provided identity, scope, or permissions
- Use Supabase RLS for row-level data isolation
- Store secrets in .env.local — never commit credentials
- No secrets in logs or error messages
- Follow OWASP Top 10

## Engine Guidance

- Complex multi-file changes, new features → Claude Code
- Quick targeted fixes, single-file changes → Codex
- Deploy, monitor, notify, schedule → Hermes
- UI/UX exploration before coding → Claude Design (human step)
- Not sure? Tell Hermes: run choose-engine

## Monitoring

- Health endpoint: /api/health
- Error tracking: Sentry
- Uptime: Uptime Kuma polling /api/health every 60s

## Deployment

- Platform: Vercel
- Production: main branch → automatic deploy
- Preview: feature branches → preview deployment

## Commit Conventions

- One commit per meaningful change
- Never commit .env.local or credentials
