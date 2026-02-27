# AutoBlogWriter Skill

Standalone Codex/agent skill for the AutoBlogWriter CLI.

## Files

- `SKILL.md` - skill instructions used by agents

## Agent Skill

If you're using agent workflows, see [SKILL.md](https://github.com/auto-blog-writer-app/autoblogwriter-skill) for the optimized command contract and usage guidance.

Install the hosted skill:

```bash
npx skills add auto-blog-writer-app/autoblogwriter-skill
```

Example prompt:

```text
/skill generate 5 blogs using these keywords: saas onboarding, activation metrics, product adoption, churn reduction, user retention
```