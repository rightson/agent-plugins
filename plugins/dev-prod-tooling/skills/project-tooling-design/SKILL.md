---
name: project-tooling-design
description: >-
  Design or review a project's bring-up and operations tooling — the dev runner
  (manage.py / run.sh / tasks) and the deploy/ops layer (Makefile /
  docker-compose / CI). Apply when creating or improving scripts that start the
  app, install deps, manage ports/processes, run migrations, build, deploy,
  snapshot/restore a DB, or orchestrate dev-vs-prod. Triggers on requests like
  "write a manage.py", "set up a Makefile for deploy", "a one-command bring-up",
  "clean up our dev scripts", or "how should dev and prod tooling be split".
---

# Project tooling design — split along the dev/deploy seam

A project's "how do I run this" layer is usually **two different problems wearing
one coat**. Conflating them produces a Makefile that fights control flow, or a
Python script that reimplements a dependency graph. The wisdom below comes from a
real `manage.py` × `Makefile` pair: keep them separate, pick the tool that fits
each problem's *shape*, and make both speak the same values.

Use this skill when authoring new tooling, reviewing existing tooling, or
deciding "should this go in the dev runner or the ops layer?"

## 1. Draw the line at the dev/deploy seam

These are different problems. Don't merge them; let each own its territory and
never reach into the other's.

| | Dev runner | Ops / deploy layer |
|---|---|---|
| Serves | the developer's machine / worktree | production (containers) |
| Typical job | start app, hot-reload, install deps, free ports, migrate | build image, bring online, snapshot/restore, logs |
| Shape of the problem | **control flow + bootstrap** | **dependency graph + idempotent steps** |
| Default action | one command brings the whole stack up | bare invocation prints help — never deploys |
| Process model | foreground multi-process, Ctrl+C reaps cleanly | detached/background containers |

The dev runner from the reference pair handles: self-bootstrapping installers,
port auto-shift across worktrees, health-check polling, multi-process
process-group teardown, a local "production-style" preview. The ops layer handles
exactly the linear, idempotent chain: `deploy: preflight snapshot up`. Neither
crosses over.

## 2. Pick the tool by the problem's shape, not by preference

This is the load-bearing decision. Match the tool to what the work actually is:

- **Dev side = real program logic → a real language (e.g. Python, stdlib-only).**
  Reach for this when the work has conditionals, loops, signal handling, and a
  bootstrap need:
  - *Must run before any dependency is installed* — so it can install the package
    managers themselves (`corepack` for pnpm, `curl | sh` for uv) and then put
    the new binaries back on `PATH`. A task runner can't bootstrap itself this way.
  - *Real control flow* — port collision detection + block-shift, health polling,
    `start_new_session=True` + `killpg` to reap grandchild workers. Expressing this
    in `make` is misery; in code it's clear.
  - *Zero external dependency to invoke* — `python3 manage.py` runs anywhere; a
    newcomer doesn't have to learn the runner's conventions first.

- **Ops side = a few fixed actions on a linear dependency chain → a task runner
  (e.g. `make`).** `deploy: preflight snapshot up` is `make`'s native tongue.
  Rewriting it in a general-purpose language is using a cannon on a sparrow.

> The boundary lives at the **nature of the problem** (dev needs control flow +
> bootstrap; prod needs a dependency graph + idempotence), not at technical taste.

## 3. Make both layers speak the same values

Two tools, one value system. Whatever the language, hold these:

- **Default safe — destructive actions are opt-in.** Bare `make` prints help so a
  stray keystroke never rebuilds prod (`.DEFAULT_GOAL := help`). The dev runner
  only kills *its own* leftover processes (attribute by working directory); a
  foreign process is moved around (port shift), never killed.
- **Record before you mutate.** Encode "snapshot first" into the dependency order:
  `deploy: preflight snapshot up` runs preflight checks and a DB dump *before* it
  touches the running service. Don't rely on the operator remembering.
- **One tool, many environments — switch by env file, never by copying the
  script.** `--env-file .env.prod` / `ENV=.env.staging` select the target; the
  wizard even templates from the matching `<file>.example`. Resist forking the
  script per environment.
- **Speak human.** Colorized `info/ok/warn/err`; a bare invocation prints a
  friendly overview, not a terse usage error; on shutdown, report exactly which
  PID was killed and which port was freed. Generate the help text from `##`
  comments so docs can't drift from code.
- **Self-explanatory side effects.** Name containers/volumes/projects so
  `docker ps` reads like a sentence (service + port + worktree); persist any
  derived state (a shifted port block) back to the env file so the next run is
  identical.

## 4. Design the handoff, not a wall

The two layers should meet at exactly one seam and hand off cleanly. In the
reference pair, the dev runner can already serve a **production-shaped** build
(built SPA + single worker + same-origin API) while still running in the
foreground locally. The moment you want containerization, background persistence,
and automated backups, control passes to the ops layer.

> Dev runner: "get the app running for a human to look at" (dev loop + local prod
> rehearsal). Ops layer: "make the app a service that stays alive on its own"
> (containers, background, backup, restore).

Give the dev runner a `serve`-style command that rehearses prod locally, so the
jump to the real ops layer is small and predictable. They overlap in *intent* at
that seam but never in *responsibility*.

## 5. Checklist when writing or reviewing tooling

- [ ] Is dev bring-up separated from prod ops, each owning its territory?
- [ ] Does each layer use the tool that fits its shape (control-flow/bootstrap →
      a language; dependency-graph/idempotent → a task runner)?
- [ ] Can the dev runner bootstrap from a clean machine (install missing package
      managers, fix `PATH`) with zero pre-installed deps beyond the base runtime?
- [ ] Is the destructive path opt-in (bare invocation is safe / prints help)?
- [ ] Is "snapshot/record before mutate" enforced by ordering, not by memory?
- [ ] Is multi-environment handled by an env-file switch, not a copied script?
- [ ] Are processes/ports reaped and *reported* on shutdown; are own-vs-foreign
      processes distinguished before anything is killed?
- [ ] Is help/usage generated from the source so it can't go stale?
- [ ] Is there a single clean dev→prod handoff (a local prod rehearsal command)?

## One-line summary

Split tooling along the natural dev/deploy seam; give each side the tool that
fits its problem's shape (a self-bootstrapping language for dev, a
dependency-graph task runner for prod); make both speak one value system —
destructive ops opt-in, record-before-mutate, env-file switching, speak human —
and let them hand off cleanly at a single `serve`↔`deploy` seam.
