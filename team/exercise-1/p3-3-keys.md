# P3.3: The keys of `.pre-commit-config.yaml`

> Task E1-05, Francisco. Our file:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.28.0
    hooks:
      - id: gitleaks
```

| Key | Meaning |
|---|---|
| `repos` | Top-level list of the repositories that provide hooks. Each `-` item is one hook repository. We have one. |
| `repo` | Where pre-commit gets the hook code: the Git URL of the official Gitleaks repository. That repository has a `.pre-commit-hooks.yaml` that defines its hooks. |
| `rev` | The Git revision (tag or commit) of that repository to check out: `v8.28.0`. pre-commit clones the repo at this revision, builds the hook once and caches it. |
| `hooks` | The list of hooks to use from that repository (a repo can offer several). |
| `id` | Which hook: `gitleaks`, as named in the repo's `.pre-commit-hooks.yaml`. It scans the staged changes and makes the commit fail if it finds a secret. |

## Why `rev` is pinned

- **Reproducibility**: every team member and every run uses the same Gitleaks version, with the same rules.
  A moving ref like `main` would give different results on different machines and days.
- **Supply chain**: the hook is code that runs on our laptop at every commit. With a moving ref, a change in the
  upstream repo (a bug, or a compromised maintainer account) would run on our machine without any review by us.
- **Tag vs SHA**: a tag like `v8.28.0` can be moved by whoever controls the repo. A commit SHA cannot.
  The stronger form is `rev: 4fb43823ef3d152d239e92d7d5cb04783b548062  # v8.28.0` (the commit the tag points to today).
  This is the same rule we follow for GitHub Actions (pin to a SHA).
- **Updates stay controlled**: we update on purpose with `pre-commit autoupdate` (or `autoupdate --freeze` to write the SHA),
  and the change goes through a normal commit and review.
