# s8sskills / __VENDOR_ID__

Serverless skills for **__VENDOR_NAME__** — reusable, agent-ready instructions
that teach your AI coding agent how to build and deploy serverless apps on
__VENDOR_NAME__.

Part of [s8sskills](https://s8sskills.com): one skill pack per cloud vendor.

## Install

Install every skill in this pack into your agent (Claude Code, etc.):

```sh
npx skills add s8sskills/__VENDOR_ID__
```

Or install a single skill:

```sh
npx skills add https://github.com/s8sskills/__VENDOR_ID__/tree/main/skills/<skill-name>
```

`npx skills` is the open agent-skills installer ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
It drops each skill into your agent's skills directory (e.g. `.claude/skills/`),
where the agent picks it up automatically when a task matches the skill's
`description`.

## Skills

| Skill | What it does |
| --- | --- |
| [`__VENDOR_ID__-project-setup`](skills/__VENDOR_ID__-project-setup/SKILL.md) | CLI install, auth, and verification. Foundation the others build on. |

## Layout

Skills follow the standard discovery layout — one directory per skill, each with
a `SKILL.md` whose YAML frontmatter declares `name` and `description`:

```
skills/
  __VENDOR_ID__-project-setup/SKILL.md
```

## Contributing

New __VENDOR_NAME__ serverless skill ideas welcome. Add a
`skills/<name>/SKILL.md` with `name` + `description` frontmatter and open a PR.
Keep each skill focused on one task, with concrete commands and a verification
step.

## License

See [LICENSE](LICENSE).
