<!-- Template for docs/install.md of a skill repository. Replace owner/repo, skill-name, marketplace (the "name" in .claude-plugin/marketplace.json) and the [bracketed] text, then delete this comment. -->

# Installation

Choose one method below, then check the [Requirements](#requirements).

## skills CLI

```bash
npx skills add owner/repo
```

Update:

```bash
npx skills update
```

## GitHub CLI

```bash
gh skill install owner/repo skill-name
```

Update:

```bash
gh skill update
```

## Claude Code plugin

```bash
claude plugin marketplace add owner/repo
claude plugin install skill-name@marketplace
```

Update:

```bash
claude plugin marketplace update marketplace
claude plugin update skill-name@marketplace
```

## Codex plugin

```bash
codex plugin marketplace add owner/repo
codex plugin add skill-name@marketplace
```

Update:

```bash
codex plugin marketplace upgrade marketplace
codex plugin add skill-name@marketplace
```

## Antigravity plugin

```bash
agy plugin install https://github.com/owner/repo
```

Update: Re-run the same command.

## Manual clone

```bash
git clone https://github.com/owner/repo ~/repo
mkdir -p ~/.claude/skills && ln -s ~/repo/skills/skill-name ~/.claude/skills/skill-name                  # Claude Code
mkdir -p ~/.agents/skills && ln -s ~/repo/skills/skill-name ~/.agents/skills/skill-name                  # Codex
mkdir -p ~/.gemini/config/skills && ln -s ~/repo/skills/skill-name ~/.gemini/config/skills/skill-name    # Antigravity
```

Update:

```bash
git -C ~/repo pull
```

## Requirements

[The programs and Python packages the skill needs, with the versions it was checked with.]
