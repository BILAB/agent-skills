# BILAB Agent Skills

English | [日本語](README.ja.md)

A marketplace for agent skills published by members of the Computational Biology Laboratory (BILAB; Prof. Terada), Graduate School of Agricultural and Life Sciences, The University of Tokyo. Install a skill with the commands below.

Claude Code:

```bash
claude plugin marketplace add BILAB/agent-skills
claude plugin install <skill>@bilab
```

Codex:

```bash
codex plugin marketplace add BILAB/agent-skills
codex plugin add <skill>@bilab
```

## Skills

The following skills for AI agents are currently available.

| Skill | Objective |
| --- | --- |
| [reaction-draw](https://github.com/t-0hmura/reaction-draw) | Draw chemical structures and reaction mechanisms with curved arrows, as PNG, SVG and CDXML files |
| [peer-review](https://github.com/t-0hmura/peer-review) | Run a peer review simulation of a manuscript with independent reviewer models and an editor |
| [md-flow](https://github.com/BILAB/md-flow) | Run AMBER force-field molecular dynamics of enzyme–substrate complexes, with trajectory analysis, MM/PBSA, snapshot sampling and reports |

## Adding a skill (for members)

To register your own skill, follow the steps below and open a pull request (or ask an AI agent to do it).

1. Configure your skill's GitHub repository as a plugin: place the skill in `skills/<skill>/SKILL.md`, and add `.claude-plugin/plugin.json` (Claude Code) and `plugin.json` (Codex) at the root (see [reaction-draw](https://github.com/t-0hmura/reaction-draw) for an example). Validate it with `claude plugin validate .`. Templates for `SKILL.md`, `README.md` and `docs/install.md` are in [templates/](templates/).
2. Fork this repository and create a branch:

   ```bash
   gh repo fork BILAB/agent-skills --clone
   cd agent-skills
   git switch -c add-<skill>
   ```

3. Add your skill to the `plugins` list in both catalogs:

   `.claude-plugin/marketplace.json` (Claude Code):

   ```json
   {
     "name": "<skill>",
     "source": {"source": "github", "repo": "<owner>/<repo>"},
     "description": "<what the skill does, in one sentence>"
   }
   ```

   `.agents/plugins/marketplace.json` (Codex):

   ```json
   {
     "name": "<skill>",
     "source": {"source": "url", "url": "https://github.com/<owner>/<repo>.git"},
     "policy": {"installation": "AVAILABLE", "authentication": "ON_INSTALL"},
     "category": "Productivity"
   }
   ```

   Also add a row for your skill to the table under "Skills" in `README.md` and `README.ja.md`.

4. Commit, push, and open a pull request:

   ```bash
   git commit -am "Add <skill>"
   git push -u origin add-<skill>
   gh pr create --repo BILAB/agent-skills --fill
   ```

Once the pull request is merged, the skill can be installed as `<skill>@bilab`.
