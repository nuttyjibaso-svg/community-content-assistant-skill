# Community Content Assistant Skill

Shareable Codex skill repo for community-content production and QA workflows.

## Quick share message

Hey install this skill for our work:

https://github.com/nuttyjibaso-svg/community-content-assistant-skill

## Included skills

- `community-content-assistant`

## Install

```bash
git clone https://github.com/nuttyjibaso-svg/community-content-assistant-skill.git
cd community-content-assistant-skill
python3 install.py
```

The installer will:

- install Python dependencies from `requirements.txt`
- copy the skill folders into `$CODEX_HOME/skills` (or `~/.codex/skills` if `CODEX_HOME` is unset)

If the repo includes YAML-based skill tooling, `requirements.txt` includes `PyYAML` so the recipient gets it during setup.

After install, restart Codex.

## Use

Example:

```text
Use $community-content-assistant with this source bundle to draft the Discord, Facebook, X, and Website versions and flag any missing facts.
```

## Manual install

If needed, copy any folder under `skills/` into `$CODEX_HOME/skills/` manually, then install Python packages with:

```bash
python3 -m pip install -r requirements.txt
```
