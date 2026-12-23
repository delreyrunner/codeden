---
inclusion: always
---
# CodeDen (delrey fork): coding SOP

**Project category: Internal.** This is Adam's own project. Do not apply the client rules.

## What this repository is

This is Adam's private modified copy of CodeDen, an open-source app by another developer
(leonvanzyl). We take his updates into our version. We never send anything back to him: no
pull requests, no issues, no pushes to his repository.

The repository's own `AGENTS.md` and `docs/DESIGN.md` come from the original developer and
describe how CodeDen is built. Follow them for code conventions, commands and tests. This file
wins where it disagrees with them about git, branches, pushing or contributing upstream.

## Git layout

| Name | Points at | Rule |
|---|---|---|
| remote `origin` | github.com/leonvanzyl/codeden (the original) | Fetch and pull only. Pushing is blocked. |
| remote `fork` | github.com/delreyrunner/codeden (ours) | All our pushes go here. |
| branch `main` | Mirror of `origin/main` | Never edit, never commit to, never push. |
| branch `delrey` | Our version, tracks `fork/delrey` | All our work and commits go here. |

Guards that enforce this (local to this machine, not stored in git):

- `git remote set-url --push origin DISABLED` makes any push to `origin` fail.
- `git config remote.pushDefault fork` and `push.default current` make a plain `git push`
  go to `fork`.
- `.git/hooks/pre-push` rejects any push to `origin` and any push of `main` to any remote.

If this repository is cloned again on another machine, set these up again. The hook rejects
when the remote name is `origin`, or when a pushed ref targets `refs/heads/main`.

## Bringing in the original developer's updates

```sh
git switch main && git pull origin main      # main stays an exact copy of upstream
git switch delrey && git merge main          # merge, never rebase (delrey is pushed)
pnpm install && pnpm typecheck && pnpm lint && pnpm test
git push                                     # goes to fork/delrey
```

Resolve conflicts by keeping upstream's change and re-applying ours on top of it. Ask Adam
when the two cannot both be kept.

## Writing our changes so updates merge cleanly

Upstream changes fast (about 780 commits in the 60 days before 23 Dec 2026), so every line we
change in one of his files is a future merge conflict.

- Put new code in new files and folders. Use `delrey` in the folder name where a folder is
  needed, for example `apps/web/src/components/delrey/`.
- Change upstream files as little as possible: an import plus one call where our code hooks in.
- Mark every edit to an upstream file with a `// delrey:` comment that says why it is there.
  `grep -rn "delrey:" apps packages` must list every place we touch upstream code.
- Avoid database migrations where possible. The migration chain must stay linear (see
  `pnpm db:generate` in `AGENTS.md`), and upstream adds migrations often. Discuss with Adam
  before adding one.
- Before writing code, check whether CodeDen's built-in features already do the job: MCP
  servers, skills, `/` commands, hooks, agent config and automation templates.
- Do not add `changes/` fragments or edit `CHANGELOG.md`. Those feed upstream's release
  process. Record our changes in the commit messages (conventional commits, as `AGENTS.md`
  says).
- Do not run or change the release workflow (`.github/workflows/release.yml`); it publishes
  to npm under upstream's name.

## Running it

- `pnpm dev`: server on 127.0.0.1:4318 and the UI on http://localhost:5173, with the Fake
  provider (no agent credits spent). Data in `.codeden-dev/`.
- `pnpm desktop:dev`: the desktop app from this checkout.
- `pnpm build`, then `node apps/cli/dist/cli.js`: our built version with real agents.
