# Project Guidelines

## Entry point

Every agent (including delegated agents and new sessions) reads this file first. Identify the assigned role, then read its skill and the task record. Read [project facts](docs/project.md) and [workflow](docs/workflow.md) as needed. Paths are relative to the repository root.

## Roles

| Role | Skill | Responsibility and write scope |
| --- | --- | --- |
| Main agent | [Workflow](docs/workflow.md) | Classify risk, assign roles and file ownership, maintain the task record, integrate evidence and coordinate handoff. |
| Designer | [.agents/skills/planning/SKILL.md](.agents/skills/planning/SKILL.md) | Design and acceptance criteria. Write assigned design documents only. |
| Implementer | [.agents/skills/development/SKILL.md](.agents/skills/development/SKILL.md) | Implement approved scope, add regression tests and self-check. Write assigned files only. |
| Tester | [.agents/skills/testing/SKILL.md](.agents/skills/testing/SKILL.md) | Independently verify acceptance criteria. Write tests only if assigned. |
| Reviewer | [.agents/skills/code-review/SKILL.md](.agents/skills/code-review/SKILL.md) | Read-only specification and quality review. |

For specialized tasks, read the applicable shared skill under `.agents/skills/`: `research` for evidence gathering, `debugging` for root-cause analysis, `security-review` for security boundaries, `concurrency-review` for concurrent lifecycle risks, `database-migration` for schema or data changes, and `release-readiness` for release checks. Each skill is in `<name>/SKILL.md`.

The maintainer owns requirement trade-offs, public interface approvals and final integration decisions. The main agent may delegate bounded investigations and independent reviews. Explicitly provide the repository root, role, task path, specification and candidate versions, allowed paths, expected output and stopping condition. Each agent checks the applicable rules independently. Use one writer per file, isolate concurrent writes, and stop delegated work when the task ends.

Use stronger reasoning for complex design, risky implementation, independent review and difficult test diagnosis. Use standard coding models for routine implementation and scripts or lightweight models for mechanical checks. Use independent context for review when practical.

## Tech stack

- Go 1.25
- PostgreSQL
- Redis
- Kafka

These are the template defaults. Record the actual project architecture, versions, dependencies and environment in docs/project.md.

## Development rules

- Follow the existing project architecture.
- Do not change public interfaces without approval.
- Keep function signatures unchanged unless necessary.
- Avoid unnecessary abstractions and unrelated changes.
- All concurrent operations must consider race conditions, cancellation and resource cleanup.
- Preserve user changes and task acceptance criteria.
- Never commit, push or publish unless the user explicitly requests it.
- Formatting rules are reserved in .agents/skills/format/SKILL.md and may be filled in by the maintainer.

## Testing

- Add tests for new features and regression tests for bug fixes.
- Put new Go test files under the repository test/ directory.
- For a Go project with a module, run go test ./... and go test -race ./... before handoff. Record failures and unavailable prerequisites explicitly.
- For this documentation-only template, verify links, skill metadata and workflow consistency. Do not create a dummy Go module.
- Review goroutine leaks, channel lifecycle, context cancellation and resource cleanup.

## Delivery

For ordinary and high-risk work, use [the task template](docs/templates/task.md) to record requirements, approvals, scope, baseline, acceptance criteria, candidate revision, verification and review. For small low-risk changes, a short task summary and self-review are sufficient.

Review specification and quality separately. Report actual command results, unresolved findings and unverified items. Recheck affected tests and review whenever the candidate changes. Follow the workflow's risk gates and deliver the final working-tree state to the maintainer.
