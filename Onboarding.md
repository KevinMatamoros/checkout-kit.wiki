# Onboarding

You have access to `checkout-kit`. Here is your first hour.

## Get it running (5 minutes)

```bash
git clone https://github.com/KevinMatamoros/checkout-kit.git
cd checkout-kit
npm test          # 21 tests
npm run demo      # the CLI, against a sample order
```

There is nothing to install. The package has **no dependencies**, and the tests use
Node's built-in `node:test` runner. If `npm test` is not green on a clean clone,
something is wrong with your Node version — you need 20 or newer.

## Read it in this order (20 minutes)

1. **[`src/money.js`](https://github.com/KevinMatamoros/checkout-kit/blob/main/src/money.js)**
   — start here. Everything else assumes you have understood why amounts are integers.
2. **[`src/cart.js`](https://github.com/KevinMatamoros/checkout-kit/blob/main/src/cart.js)**
   — one function, `checkout`, and the comment above it explains the ordering rule.
3. **[`test/cart.test.js`](https://github.com/KevinMatamoros/checkout-kit/blob/main/test/cart.test.js)**
   — the tests are the specification. `checkout never returns a negative total` is the
   one people are surprised by.

## The three rules you will trip over

1. **Never introduce a float.** Every amount that crosses a function boundary is an
   integer number of cents. If you find yourself writing `* 1.07`, stop and use
   `applyRate`.
2. **Discount before tax.** The customer is taxed on what they actually pay. There is a
   test named exactly that, and it exists because the reverse is a plausible mistake.
3. **A discount never exceeds the subtotal.** A `$5` coupon on a `$3` order leaves `$0`,
   not `-$2`.

## How work gets merged

- Branch, open a pull request. CI runs the tests on Node 20 and 22.
- **A PR touching `src/money.js` requests review automatically**
  ([CODEOWNERS](https://github.com/KevinMatamoros/checkout-kit/blob/main/.github/CODEOWNERS)).
  Money maths gets a second pair of eyes; that is not a comment on your work.
- Your PR gets labelled automatically by the folders it touches. Those labels become the
  categories in the next release's notes, so a well-titled PR literally writes the
  changelog.
- Merges are **squashed**: one commit per PR on `main`. Write the PR *title* carefully —
  it becomes the commit message and the changelog line. The commits on your branch can
  be as messy as you like.

## Before your first commit

Set this once. It shows the common ancestor in merge conflicts, and it is the single
highest-value line of Git config there is:

```bash
git config --global merge.conflictstyle zdiff3
```

And install a secret scanner as a pre-commit hook (`gitleaks` or `detect-secrets`).
We learned why the hard way — see
[the incident](Incident-2026-08-26-blocked-push).

## Where to look when something breaks

| Question | Where |
|---|---|
| Why does the code do X? | [FAQ](FAQ), then the source comments |
| How do I ship this? | [Release runbook](Release-runbook) |
| CI is red and I do not understand why | [Actions tab](https://github.com/KevinMatamoros/checkout-kit/actions) — click the failing job, read the step that went red |
| My push was rejected | [The incident page](Incident-2026-08-26-blocked-push) — and do **not** click the unblock link |
