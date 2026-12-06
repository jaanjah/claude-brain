---
name: forgejo-pr
description: Use when opening, checking, reviewing or commenting on a pull request or issue in a repo whose remote is the Forgejo server git.tailb30ba6.ts.net. Covers the fj CLI, which replaces gh there.
---

# Pull requests on Forgejo with fj

Repos on `git.tailb30ba6.ts.net` use `fj` (forgejo-cli), not `gh`. The `fj` wrapper from nixos-config sets the host and logs in from KWallet. In Claude sessions it acts as `agent-claude`, while commits stay authored and signed as Jaan. The git-workflow rules apply unchanged: branch from `origin/main`, finish with a PR, and Jaan merges.

## Run fj in its plain form

`fj` reaches KWallet only outside the sandbox, and the sandbox exclusion matches the plain `fj …` form only.

- Point `fj` at the repo with `-C <path>`. Never write `cd x && fj …`.
- Write bodies to a file with the Write tool and pass `--body-file`. Never use `--body "$(…)"`.

## Open a pull request

```bash
git push -u origin feat/x
fj pr create -C <repo> --base main --head feat/x --body-file <file> "feat: Add x"
```

The title follows Conventional Commits. A `WIP: ` prefix opens a draft. `fj` infers the repo from the checkout's remote. Mention every PR by its full URL: `https://git.tailb30ba6.ts.net/<owner>/<repo>/pulls/<n>`.

## Follow up

| Task | Command |
|------|---------|
| List PRs | `fj pr search -C <repo>` |
| Read body, comments, diff | `fj pr view -C <repo> <n>`, then `comments`, `diff`, `files` or `commits` |
| Mergeability and CI | `fj pr status -C <repo> <n>`; add `--wait` to block until checks finish |
| Comment | `fj pr comment -C <repo> <n> --body-file <file>` |
| Edit title or body | `fj pr edit -C <repo> <n> …` |
| Issues | `fj issue create`, `fj issue view <n>`, `fj issue comment <n> --body-file <file>` |

## Never
- Never run `fj pr merge`, `fj repo delete`, or release or tag writes. Jaan merges, and these commands ask first.
- Never put a Forgejo token in a file or a command line. A missing token means the KWallet entry `service=forgejo user=<login>` is missing, and adding it is Jaan's job.
