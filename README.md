# Agent Skills

A collection of agent skills for AI-assisted workflows.

## Quick Start

```bash
npx skills add aaronvanston/agent-skills
```

Supports Claude Code, OpenCode, Codex, and Cursor.

## Skills

| Skill | What it does |
|-------|-------------|
| [code-ambition](skills/code-ambition) | Build toward the model the code should have. Covers code-judo refactors, deletion of stale paths, current shape as evidence not authority, and no earned depth/no abstraction. |
| [creating-presentations](skills/creating-presentations) | Bold, minimal, dark-first slide decks and pitch decks. Covers narrative structure, slide copywriting, visual design, speaker notes, and async investor decks. |
| [convex](skills/convex) | Convex backend development - queries, mutations, actions, schemas, realtime, file storage, HTTP endpoints, cron jobs, migrations, AI agents, security, and convex-helpers patterns. 18 references, 11 rules. |
| [fix-ci](skills/fix-ci) | Diagnose and repair failing CI at its causal owner. Keeps PR-owned failures in place, isolates target-branch regressions, distinguishes provider incidents and flakes, and establishes merge order and confidence. |
| [tanstack-table](skills/tanstack-table) | TanStack Table v8 - column definitions, row models, sorting, filtering, pagination, grouping, expanding, row selection, virtualization, state management, and rendering. 15 references. |
| [testing-end-to-end](skills/testing-end-to-end) | Validate runtime behavior with real evidence. Covers browser interaction, API/CLI exercise, screenshots or clips, no-error checks, representative state, and blocker recovery. |
| [wiki-setup](skills/wiki-setup) | Initialize a markdown-based wiki knowledge base in any repo. Creates directory structure, writing guide, agent config, and starter templates. |
| [wiki-meeting-ingest](skills/wiki-meeting-ingest) | Ingest a meeting transcript into a markdown wiki. Creates cleaned transcripts, structured notes, person profiles, term stubs, and feature evidence. |
| [wiki-term-research](skills/wiki-term-research) | Create deeply researched wiki term entries with web research, practical examples, external citations, and cross-references. |
| [writing-tests](skills/writing-tests) | Write high-signal automated tests and avoid test theatre. Covers behavior-first assertions, right-layer testing, fake integration tests, snapshots, goldens, and runner discipline. |

## Contributing

Edit the files in `skills/`. Keep `SKILL.md` concise and use supporting docs for detail.

## License

MIT
