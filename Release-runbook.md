# Release runbook

A procedure, not a description of the code — which is exactly why it lives in the wiki
and not in `/docs`. It has not changed since the repository was created, while the code
has changed several times.

## Cutting a release

```bash
git switch main && git pull
npm test                      # must be green before anything else

npm version minor             # bumps package.json AND creates the annotated tag
git push --follow-tags        # plain `git push` does NOT send tags
```

That is the entire process. Everything after the push is automated.

### What happens after you push the tag

[`.github/workflows/release.yml`](https://github.com/KevinMatamoros/checkout-kit/blob/main/.github/workflows/release.yml)
fires on `tags: ['v*']` and:

1. Runs the tests. **A red test suite stops the release.**
2. Asserts the tag matches the `version` in `package.json` — which is why we use
   `npm version` rather than `git tag` by hand. The two cannot drift.
3. Creates the GitHub Release with notes generated from the PR titles merged since the
   previous tag, grouped by label per
   [`.github/release.yml`](https://github.com/KevinMatamoros/checkout-kit/blob/main/.github/release.yml).

Nobody opens the web UI. Nobody writes release notes.

## Choosing the number

| Bump | When |
|---|---|
| `npm version patch` | A bug fix. Every caller keeps working. |
| `npm version minor` | New functionality. Every caller keeps working. |
| `npm version major` | A caller has to change something. |

Two changes that look small and are **major**:

- Changing the rounding behaviour of `applyRate`. Totals people have already reconciled
  against would move.
- Changing the order in which discount and tax are applied. Same reason.

Adding a discount code is a **minor**. Fixing a typo in a label is a **patch**.

## If a release goes wrong

**Never move a published tag.** Whoever already fetched it keeps the old one and never
finds out. Tags are immutable by social contract, not by enforcement — which is exactly
why the rule has to be a habit.

Ship forward instead:

```bash
git revert <bad-sha>          # revert, not reset — main is shared history
npm test
npm version patch
git push --follow-tags
```

If the release was cut but should never have existed, mark it as a pre-release or delete
the *release* in the UI — but leave the tag alone, and follow it with a real patch.

## If a secret leaks

**Rotate first. Clean up after.**

1. Revoke or rotate the credential at the provider. Immediately.
2. *Then* clean the history (`git filter-repo`).
3. Then everyone re-clones.

Deleting the commit does not invalidate the token. See
[the incident](Incident-2026-08-26-blocked-push) for the full reasoning and the exact
commands.

## Checklist

- [ ] `main` is green in [Actions](https://github.com/KevinMatamoros/checkout-kit/actions)
- [ ] `npm test` passes locally on a clean clone
- [ ] The version bump matches the size of the change (see the table above)
- [ ] `git push --follow-tags`, not `git push`
- [ ] The Release appeared and its notes read correctly — if a PR is in the wrong
      category, fix its **label**, not the notes
