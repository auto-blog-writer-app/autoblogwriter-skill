# AutoBlogWriter Skill

Standalone Codex/agent skill for the AutoBlogWriter CLI.

## Files

- `SKILL.md` - skill instructions used by agents

## Install via skills.sh

After this repo is pushed to GitHub, install with:

```bash
curl -fsSL https://skills.sh/install | bash -s -- \
  --repo <owner>/autoblogwriter-skill \
  --path SKILL.md
```

If your `skills.sh` variant expects a directory path, use:

```bash
curl -fsSL https://skills.sh/install | bash -s -- \
  --repo <owner>/autoblogwriter-skill \
  --path .
```

## Install via Codex skill installer

```bash
python3 "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <owner>/autoblogwriter-skill \
  --path .
```

Then restart Codex.

## Local test install

```bash
mkdir -p "$HOME/.codex/skills/autoblogwriter-cli"
cp SKILL.md "$HOME/.codex/skills/autoblogwriter-cli/SKILL.md"
```

Then restart Codex.
