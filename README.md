# audit — Claude Code skill

Audit your AI coding infrastructure (`rules/`, `skills/`, `CLAUDE.md`) against a best-practice checklist.

## Install

```bash
# Clone into your project's skills directory
mkdir -p .claude/skills
git clone https://github.com/YOUR_ORG/claude-audit-skill.git .claude/skills/audit
```

Or clone into your global Claude Code skills:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR_ORG/claude-audit-skill.git ~/.claude/skills/audit
```

## Usage

In Claude Code:

```
audit                # audit everything
audit rules          # rules only
audit skills         # skills only
audit links          # reference links only
audit help           # usage
```

## What it checks

- Rule triggers, size, conflicts, and generic content
- Skill structure, description, help subcommand, duplication with memory
- CLAUDE.md duplication and glossary quality
- Freshness of external references (CLI flags, URLs, package names, API paths)
- Markdown link validity and directory-tree consistency

## Customizing the checklist

Edit `references/best-practices.md`. The skill uses Chapter 7 as the audit standard; if that file is missing, it falls back to built-in baseline checks.

## License

Apache-2.0
