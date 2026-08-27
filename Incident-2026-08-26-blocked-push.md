# Incident · 2026-08-26 · Push protection blocked the first push

**Severity:** low — no credential was ever exposed.
**Duration:** ~4 minutes, from first rejected push to successful push.
**Author:** Kevin Matamoros

> Filed here rather than in `/docs` on purpose. An incident writeup describes *what we
> did*, not *what the code does*. It will never need to change when `src/cart.js`
> changes, and nobody reviewing a pull request needs to read it.

## Summary

The very first `git push` of this repository was rejected by GitHub push protection. The
blocking content was not a real credential — it was the **example string inside our own
secret-scanning demo instructions**. The tool fired on the material written to teach
people about the tool.

Nothing leaked. The rejected push never created a commit on GitHub.

## Timeline (UTC)

| Time | What happened |
|---|---|
| 04:14 | `gh repo create --public --source=. --push` — repository created, push begins |
| 04:14 | Push **rejected**: `GH013 — Repository rule violations found for refs/heads/main` |
| 04:14 | Violation identified: `Stripe API Key`, in `WORKSHOP.md`, across three commits |
| 04:15 | Decision: rewrite history rather than allow the secret |
| 04:15 | `git filter-branch` over all refs; `refs/original` deleted, reflog expired, `gc --prune=now` |
| 04:15 | Demo instructions rewritten to generate the string at the terminal |
| 04:15 | Push succeeds; tag `v1.0.0` pushed; Release workflow creates the release |

## What GitHub actually said

```
remote: - GITHUB PUSH PROTECTION
remote:     Resolve the following violations before pushing again
remote:     - Push cannot contain secrets
remote:       —— Stripe API Key ——
remote:        locations:
remote:          - commit: d6b5561  path: WORKSHOP.md:118
remote:          - commit: 29149e0  path: WORKSHOP.md:130
remote:          - commit: 183fb2e  path: WORKSHOP.md:152
remote:        (?) To push, remove secret from commit(s) or follow this URL to allow the secret.
```

Note what it did **not** do: it did not warn and let the push through. The commits were
refused at the server, so the string never existed on GitHub in any form.

## Root cause

`WORKSHOP.md` contained a literal line for the facilitator to copy and paste:

```
echo 'const stripeKey = "sk_live_<24 characters>";' >> src/config.js
```

The value used was Stripe's own published sample key. It grants access to nothing. But
push protection matches on the **shape** of a credential, not on whether it is live —
which is correct behaviour: a scanner that tried to validate every match before blocking
would let real keys through while it checked.

The mistake was ours: **a repository should not contain key-shaped literals**, not even
in documentation, not even as an example. That is the very lesson the file was written
to teach.

## The decision that mattered

The rejection message offers a URL that unblocks the push. We did not use it.

Two options were on the table:

1. **Click the unblock URL.** Fastest. Records a bypass on the repository's security
   tab, and permanently bakes a key-shaped string into the history.
2. **Rewrite the history.** The commits had **never been pushed anywhere**, so nobody
   else had them. Rewriting was free of consequences.

Rule applied: *private history you rewrite; public history you correct by adding.* The
history was private, so option 2 was not merely allowed — it was the correct one.

```bash
git filter-branch -f \
  --tree-filter "sed -i.bak 's/<the literal>/sk_live_EXAMPLE_REMOVED/g' WORKSHOP.md; rm -f WORKSHOP.md.bak" \
  --tag-name-filter cat -- --all

git for-each-ref --format='%(refname)' refs/original | xargs -n1 git update-ref -d
git reflog expire --expire=now --all
git gc --prune=now
```

Three details worth remembering:

- **`--tag-name-filter cat`** — without it, `v1.0.0` keeps pointing at the *old*,
  un-rewritten commit, and the tag drags the secret back in.
- **`-- --all`** — rewrites every ref, not just the current branch. The
  `feature/loyalty-discount` branch was built on top of the offending commit and
  needed the same treatment.
- **`refs/original` and the reflog** — `filter-branch` deliberately keeps the old
  commits reachable so you can undo. Until you delete those refs and expire the
  reflog, the string is still in the object database.

## The fix

The demo no longer ships a key-shaped string. It generates one at the terminal:

```bash
printf 'const stripeKey = "sk_live_%s";\n' "$(openssl rand -hex 12)" >> src/cart.js
```

Same demonstration, nothing committed.

## What worked

- **Push protection did exactly its job**, on the very first push, with no configuration
  from us. It is on by default for public repositories.
- The failure happened **before** anything reached GitHub. There was no window in which
  the string was fetchable, forkable or indexable.

## What we would do differently

- **Never write a credential-shaped literal into a repository**, including in docs and
  including published sample values. Generate them at runtime.
- Run a local `gitleaks` or `detect-secrets` **pre-commit hook**, so this is caught
  before it reaches a remote at all. Push protection is the second line of defence; it
  should not be the first one you meet.

## The part that would have mattered if this had been real

It was not. But if the string had been a live credential, the rewrite above would have
been **step two, not step one**:

1. **Revoke or rotate the credential at the provider. Immediately.**
2. Then clean the history.
3. Then have everyone re-clone.

Deleting a commit does not invalidate a token. Once a secret has been pushed anywhere,
assume it was cloned, forked, cached by the API, or indexed by a bot. The only action
that actually ends the exposure is revocation at the provider.
