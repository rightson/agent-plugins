# rightson-agent-plugins

A [Claude Code](https://claude.com/claude-code) plugin marketplace. Distilled
engineering wisdom, packaged as installable skills.

## Install

```text
/plugin marketplace add rightson/agent-plugins
/plugin install dev-prod-tooling@rightson-agent-plugins
```

Then confirm the skill is available:

```text
/help
```

You should see `project-tooling-design` listed under the `dev-prod-tooling`
plugin.

## Plugins

### `dev-prod-tooling`

Ships the **`project-tooling-design`** skill.

Claude auto-invokes it when you design or review a project's bring-up and
operations tooling — the dev runner (`manage.py` / `run.sh` / task scripts) and
the deploy/ops layer (`Makefile` / `docker-compose` / CI). It encodes one core
idea:

> Split tooling along the natural **dev/deploy seam**; give each side the tool
> that fits its problem's shape (a self-bootstrapping language for dev, a
> dependency-graph task runner for prod); make both speak one value system —
> destructive ops opt-in, record-before-mutate, env-file switching, speak human —
> and let them hand off cleanly at a single `serve`↔`deploy` seam.

It will surface this on requests like "write a manage.py", "set up a Makefile for
deploy", "give me a one-command bring-up", or "how should dev and prod tooling be
split".

## Repo layout

```text
.
├── .claude-plugin/
│   └── marketplace.json          # marketplace manifest (lists the plugins below)
└── plugins/
    └── dev-prod-tooling/
        ├── .claude-plugin/
        │   └── plugin.json       # plugin manifest
        └── skills/
            └── project-tooling-design/
                └── SKILL.md       # the skill
```

## License

MIT
