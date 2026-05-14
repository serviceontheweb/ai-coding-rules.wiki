# Production Discipline for AI Coding Agents

## Why this exists

AI coding agents can write code, update documentation, create migrations, edit deployment notes, and report progress. In real projects, this creates risk if the running system, repository, database schema, and status notes drift apart.

Production discipline means agents must keep four things aligned:

- committed code
- deployed code
- database schema
- status/progress claims

## The four rule packs

AI Coding Rules now includes four production-discipline rule packs:

1. Deployment Integrity
2. Schema Discipline
3. Status Truthfulness
4. No Phantom References

## Deployment Integrity

The running system must match the committed repository state. Agents should not edit code directly on a server. Deployment should happen through version control or a committed deployment pipeline. Process definitions should live in the repo.

Link:
https://github.com/serviceontheweb/ai-coding-rules/blob/main/rules/deployment-integrity.md

## Schema Discipline

Database schema must be represented by committed migration files. Agents should not create or alter tables inside application startup code. If live schema exists but is not represented in the repo, documenting and converting it into migrations is a real task.

Link:
https://github.com/serviceontheweb/ai-coding-rules/blob/main/rules/schema-discipline.md

## Status Truthfulness

Agents must not claim "done", "passing", "implemented", or "deployed" unless there is evidence. Plans, assumptions, partial edits, and intended future work are not completion.

Link:
https://github.com/serviceontheweb/ai-coding-rules/blob/main/rules/status-truthfulness.md

## No Phantom References

Code should not reference things that do not exist. This includes API routes with no handler, database tables or columns with no migration, imports with no source, config keys nothing reads, and process entries with no committed definition.

Link:
https://github.com/serviceontheweb/ai-coding-rules/blob/main/rules/no-phantom-references.md

## Seeded lesson

The repo includes a sanitized seeded lesson that shows how deployed code, committed code, live schema, and status notes can drift apart.

Link:
https://github.com/serviceontheweb/ai-coding-rules/blob/main/templates/LESSONS-seeded.md

The lesson is intentionally public-safe. It should not contain IPs, hosts, usernames, private paths, client names, project names, or infrastructure details.

## How to use this

In a project using AI Coding Rules:

1. Copy or inherit AGENTS.md.
2. Include the rules/ directory.
3. Add the four production-discipline rule packs.
4. Keep LESSONS.md updated with reusable mistakes.
5. Keep CHANGELOG.md updated with completed user-visible changes.
6. Before enhancement work on a deployed system, reconcile repository, deployed state, schema state, and status claims.

## Rule of thumb

If the agent cannot prove it from committed code, migration files, command output, or deployment evidence, it should report uncertainty instead of claiming completion.
