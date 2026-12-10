# P3.6: How the pre-commit hook is bypassed or missed, and the server-side control

> Task E1-07, Francisco.

The Gitleaks hook runs only on the developer's machine, only if it was installed, and only on staged changes.
So it is a useful first filter, not a guarantee.

## Ways it is bypassed or missed

1. **Skipped on purpose**: `git commit --no-verify` (or `-n`) skips all hooks, and `SKIP=gitleaks git commit ...` skips just this one.
   Anyone in a hurry, or annoyed by a false positive, can do it.
2. **Never installed**: the config file is in the repo, but the hook itself lives in `.git/hooks/`, which is not cloned.
   A fresh clone where nobody ran `pre-commit install` (or a machine without pre-commit) commits with no scan at all.
3. **Commits made outside a local clone**: editing a file in the GitHub web UI, or tools and bots that commit via the API, never run local hooks.
4. **Secrets already in history**: the hook scans only new staged changes. Anything committed before the hook existed stays.
   Our repo already has upstream files with credentials committed on purpose (`encryptionkeys/premium.key`, passwords in `data/static/users.yml`).
5. **Formats no rule detects**: Gitleaks matches known patterns (AWS keys, GitHub tokens, private keys...) plus entropy.
   A plain password in a config file, a custom internal token, or a key that looks like a documentation example (`...EXAMPLE`) can pass.

## Server-side controls we would add

- **Gitleaks in GitHub Actions** on every `push` and `pull_request` (planned as task **S3**), with `fetch-depth: 0` so it scans the
  whole history, and the action pinned to a commit SHA. The job fails if it finds a secret. It runs on GitHub, so `--no-verify` or a missing install does not matter.
- **GitHub secret scanning with push protection** (free for public repos like ours): GitHub rejects a push that contains a known token type,
  and alerts on secrets already in the repo. It also covers web UI edits.
- **Branch protection (or a ruleset) on `master`**: changes only through pull requests, and the Gitleaks check must pass before merge (task S11).

## If a key leaks anyway

1. **Revoke and rotate the key first**, at the provider. Once pushed to a public repo it must be treated as known by attackers: bots scan GitHub within minutes.
2. Check the provider's logs for use of the key while it was exposed.
3. Only then clean the history (`git filter-repo`, or BFG) if needed. Rewriting history alone is **not enough**: clones, forks, CI logs and
   caches still have the old commits, and GitHub keeps old commits reachable by their SHA for some time.
4. Add the case to the Gitleaks config or rules if the format was missed, so it is caught next time.
