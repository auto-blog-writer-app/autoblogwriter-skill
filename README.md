# AutoBlogWriter Skill

Standalone Codex/agent skill for the AutoBlogWriter CLI.

## Files

- `SKILL.md` - skill instructions used by agents

## Agent Skill

If you're using agent workflows, see [SKILL.md](./SKILL.md) for the optimized command contract and usage guidance.

Install the hosted skill:

```bash
npx skills add auto-blog-writer-app/autoblogwriter-skill
```

Example prompt:

```text
/skill generate 5 blogs using these keywords: saas onboarding, activation metrics, product adoption, churn reduction, user retention
```

## CLI Docs: Capabilities and Skill Usage

The AutoBlogWriter CLI is designed for end-to-end automation of the blog pipeline and works especially well when paired with the `autoblogwriter-cli` skill in agent workflows.

### Core CLI capabilities

- Auth and profile setup (`status`, `login`, `set-key`, `logout`)
- Workspace and integration inspection (`workspaces:*`, `integrations:*`)
- Idea generation and conversion (`ideas:generate`, `ideas:list`, `ideas:use-bulk`)
- Post operations (`posts:create`, `posts:list`, `posts:schedule-bulk`, `posts:publish-bulk`)
- Workflow orchestration (`runs:validate`, `runs:start`, `runs:status`, `runs:logs`, `runs:list`)
- Machine-readable automation with JSON-first output and payload inputs (`--json-file`, `--inline`)

For full command details, see [CLI README](../cli/README.md).

### What the skill adds

The skill provides an opinionated operating contract for agents:

- Prefer CLI commands over re-implementing API logic
- Keep JSON output enabled by default for deterministic parsing
- Validate run specs before execution
- Use exit codes and structured `error` fields for fast troubleshooting
- Follow a consistent flow for auth, workspace resolution, and mutating actions

See the full contract in [SKILL.md](./SKILL.md).

### Agentic workflows

The CLI + skill pair is meant for agentic automation:

- Agents can run end-to-end blog operations (ideas, drafts, scheduling, publishing) from prompts.
- Agents can hand generated content to downstream systems for social posts, email, and other posting mediums.
- JSON envelopes make downstream transformations and tool chaining reliable.

Important boundary: `runs:status` and `runs:logs` track this CLI workflow execution (`idea`, `draft`, `schedule`, `publish`) for a run ID. End-to-end multi-tool tracking should be managed in your orchestration layer.

### Common scenarios

1. Workspace readiness check before publishing:
   Run `status`, `workspaces:list`, and `integrations:status` to confirm credentials, target workspace, and connected channels.
2. Keyword batch to scheduled calendar:
   Generate ideas from a keyword payload, convert selected ideas into drafts, then schedule all resulting posts in one bulk command.
3. One-shot campaign publish:
   Create or collect post IDs and publish in bulk with integration-specific settings (for example, WordPress `publish` and Shopify `draft`).
4. Workflow run tracking:
   Use `runs:status` and `runs:logs` to inspect execution of workflow steps (`idea`, `draft`, `schedule`, `publish`) for a specific run ID.
5. Repeatable weekly automation:
   Store a run spec in JSON/YAML, validate it, and execute with `runs:start`; then monitor run status/logs for operational visibility.
6. Multi-medium distribution pipeline:
   Generate or publish blog content with the CLI, then pass output into automation for social posts, email campaigns, or other apps.
7. Team tracking and auditability:
   Use `runs:status` and `runs:logs` to see what was generated, scheduled, published, retried, or failed in each CLI run.
8. Agent-driven troubleshooting:
   Use the skill flow to interpret exit codes (`10`, `11`, `12`, `13`) and resolve auth, validation, network, or plan-limit issues quickly.
