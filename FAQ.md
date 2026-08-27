# FAQ

Questions people actually ask, with the reasoning that does not fit in a code comment.

---

### Why are amounts integers instead of numbers with decimals?

Because `0.1 + 0.2 === 0.30000000000000004`.

A checkout that is off by a hundredth of a cent per line looks fine in testing and
becomes a reconciliation problem at the end of the month, when someone has to explain
why the ledger and the payment processor disagree by $4.13. Integers cannot drift.

Every amount crossing a function boundary in this library is an integer number of cents.

---

### Why does `toCents(1.005)` return 101 and not 100?

Because `1.005 * 100` is `100.49999999999999` in IEEE 754, so the obvious implementation
rounds *down* to the wrong cent.

`toCents` converts the number to its shortest string representation first —
`String(1.005)` is `"1.005"` — and then shifts the decimal point across the digits
themselves. No float arithmetic is involved in the conversion.

This is the kind of thing that is worth a test with a comment, and it has one.

---

### Why does `applyRate` not just use `Math.round`?

`Math.round` rounds half toward **positive infinity**, so `Math.round(-24.5)` is `-24`.
For money you want half rounded **away from zero**, so that a refund of $24.50 and a
charge of $24.50 are the same magnitude. `applyRate` handles the sign explicitly.

---

### Why is the discount applied before tax?

Because the customer should be taxed on what they actually pay. Taxing the full subtotal
overcharges them.

It is the kind of bug that reaches accounting long before it reaches a test, so two tests
pin it down — and one of them is not the one you would expect. Flipping a single operand
also breaks `checkout never returns a negative total`, because on a fully-discounted
order the customer ends up paying tax on something that cost them nothing.

---

### An unknown discount code does nothing instead of failing. Is that a bug?

No, deliberate. A typo at the till should not fail the sale. `resolve` returns `null`,
`amountFor(null, …)` returns `0`, and the receipt reports `code: null` so the caller can
show "that code was not recognised" without the transaction ever being at risk.

---

### Why no dependencies?

Because there is nothing here that needs one, and every dependency is a supply-chain
decision plus a Dependabot PR every month. The tests use Node's built-in `node:test`.
A clean clone runs `npm test` with no install step.

---

### CI says it cannot find a secret on a fork's pull request

Working as designed. Secrets are **not** exposed to workflows triggered by pull requests
from forks — otherwise anyone could open a PR that prints your tokens.

If a workflow needs a secret to validate outside contributions, the *workflow design*
has to change (split it, or use `pull_request_target` with great care). The secret is
not the problem.

---

### Why did my `git push` get rejected?

Almost certainly push protection: the push contained something shaped like a real
credential.

**Do not click the "allow this secret" link.** Remove it, and if the history has not been
pushed anywhere yet, rewrite it. This repository's own first push was rejected exactly
this way — see [the incident](Incident-2026-08-26-blocked-push).

---

### Why is `main` full of one-commit-per-PR?

Because merges are squashed. It means `main` reads like a changelog, and reverting an
entire feature is a single `git revert` instead of an archaeology exercise.

The trade is that the intermediate commits on your branch disappear. That is a trade we
made on purpose — see the [merge-strategy discussion](https://github.com/KevinMatamoros/checkout-kit/pull/1).

---

### Where do I put a new document?

- Does it describe how the code behaves? → **`/docs` in the repo**, so it changes in the
  same pull request.
- Is it a process, a runbook, an incident, or context for humans? → **this wiki**.
- Is it a one-off you want to hand someone? → **a gist** — and remember a "secret" gist
  is *unlisted*, not private.
