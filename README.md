# LMS AI Workspace

Umbrella workspace for the LMS (learning management system) project. It holds the
[AI-DLC](AGENTS.md) process records and agent tooling, and sits beside the code
repositories, which are cloned in as siblings. The root repo tracks only the
workspace itself; the child repos are git-ignored and keep their own history.

## Repositories

| Repo | Purpose |
|---|---|
| [lms-core-api](https://github.com/the-fundamentals/lms-core-api) | Backend API (Java, Spring Boot, Gradle) |
| [lms-web-management](https://github.com/the-fundamentals/lms-web-management) | Management web UI (React, Vite, Bun) |
| [lms-terraform-iac](https://github.com/the-fundamentals/lms-terraform-iac) | AWS infrastructure for the LMS stack (Terraform) |
| [lms-bootstrap-iac](https://github.com/the-fundamentals/lms-bootstrap-iac) | Account and deployment bootstrap (Terraform) |
| [lms-serverless-functions](https://github.com/the-fundamentals/lms-serverless-functions) | Serverless functions (placeholder) |

`repos.json` is the source of truth for this list.

## Getting started

```bash
git clone https://github.com/the-fundamentals/lms-ai-workspace
cd lms-ai-workspace
mise trust && mise install        # tool versions + lefthook secret scan

# clone each child repo as a sibling directory
for r in $(jq -r '.repos[].name' repos.json); do
  git clone "https://github.com/the-fundamentals/$r" "$r"
done
```

Open `aidlc.code-workspace` in VS Code to get the root and all child repos as one workspace.

## Layout

- `aidlc/` - AI-DLC records: memory (rules), intents, knowledge. Edit `aidlc/spaces/default/memory/project.md` for project-wide rules.
- `.claude/` and `.cursor/` - AI-DLC agent tooling for Claude Code and Cursor.
- `AGENTS.md` - onboarding for AI tools.
- `repos.json`, `aidlc.code-workspace` - list of child repos.

## Working with AI-DLC

In Claude Code, run `/aidlc` with a scope or a description of what to build.
See [AGENTS.md](AGENTS.md) for details.
