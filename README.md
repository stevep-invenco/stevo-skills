# stevo-skills

Personal (non-company) agent skills, managed the same way `invenco-skills`
manages the shared library: skills live here as plain SKILL.md directories and
Vercel's [`skills`](https://www.npmjs.com/package/skills) CLI publishes them to
every coding agent on the machine.

## Layout

```text
stevo-skills/
├── skills/<name>/SKILL.md   # one directory per skill - the publish set
├── eval/                    # skill-development artifacts; never published
└── package.json             # pins the skills CLI via pnpm
```

## Publishing

```sh
nvm use && pnpm install   # first time
pnpm upskill              # publish all skills except internal ones
```

`upskill` installs canonical copies into `~/.agents/skills/` (read natively by
Codex and most agents) and symlinks them into `~/.claude/skills/` for Claude
Code. Start a new agent session afterwards to pick up changes.

Edits to `skills/` are not live - republish after every change.

## Adding / removing a skill

```sh
pnpm exec skills init skills/<name>    # scaffold, then fill in SKILL.md
pnpm upskill

pnpm downskill <name> [<name>...]      # uninstall from every agent
```

`downskill` only accepts names that have a `skills/<name>/SKILL.md` here, so it
can never remove a company skill from the shared store. It leaves the source in
place. By default, the next `upskill` reinstalls it.

To keep a skill in Git but skip it during `upskill`, set `metadata.internal`
to `true` in its frontmatter, as in [handoff](skills/handoff/SKILL.md).
Run `pnpm downskill handoff` once to remove an existing installation.

## Sanity check

```sh
pnpm exec skills add . --list
```

Lists skills included by default. To include internal skills in the list, run
`INSTALL_INTERNAL_SKILLS=1 pnpm exec skills add . --list`. If a skill is still
missing, check its YAML frontmatter for an unquoted `: ` in the description.
