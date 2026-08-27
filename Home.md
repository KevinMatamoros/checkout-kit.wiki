# checkout-kit — team wiki

> **Read this box first — it is the whole reason this wiki exists.**
>
> A GitHub wiki is a **separate Git repository** from the code:
>
> ```bash
> git clone https://github.com/KevinMatamoros/checkout-kit.wiki.git
> ```
>
> It has commits, history and diffs like any repo. But it is **not part of pull
> requests** — nothing written here is reviewed alongside a code change, and nothing
> here branches when the code branches.
>
> That single property is what makes it the right home for some things and the wrong
> home for others.

## Where things live, and why

| | Goes there | Because |
|---|---|---|
| **[`/docs`](https://github.com/KevinMatamoros/checkout-kit/tree/main/docs) in the repo** | API reference, the workshop runbook, anything describing how the code behaves | It changes **with** the code, so it must be reviewed in the same pull request |
| **This wiki** | Runbooks, onboarding, incidents, FAQ, process | It changes on a **different rhythm**, and is edited by people who do not open PRs |
| **[Gist](https://gist.github.com/KevinMatamoros/e2485be71323bef1970840a684facbc6)** | A log pasted into a ticket, a snippet worth sharing once | Ephemeral. Shareable. Not worth a commit anywhere |

**The warning sign:** the moment this wiki contains API documentation, it is already
out of date. Nobody reviewing a change to `src/money.js` will think to open the wiki.
Anything that *describes the code* has to version *with the code*.

**The reverse test:** the [release runbook](Release-runbook) has not changed in months
even though the code changed a dozen times. That is what a wiki page looks like when it
is in the right place.

## Pages

| Page | What it answers |
|---|---|
| **[Onboarding](Onboarding)** | I just got access. What do I do first? |
| **[Release runbook](Release-runbook)** | How do we cut a release, and what if it goes wrong? |
| **[Incident · 2026-08-26 · Blocked push](Incident-2026-08-26-blocked-push)** | Push protection rejected our first push. What happened and what we changed. |
| **[FAQ](FAQ)** | Why is the code like that? |

## What is deliberately *not* here

- **Why money is stored in cents**, and the other design decisions — those describe the
  code, so they live in [`src/money.js`](https://github.com/KevinMatamoros/checkout-kit/blob/main/src/money.js)
  and the [README](https://github.com/KevinMatamoros/checkout-kit/blob/main/README.md),
  where a reviewer will actually see them.
- **The workshop demo script** — it has to stay in step with the code it demonstrates,
  so it is [`WORKSHOP.md`](https://github.com/KevinMatamoros/checkout-kit/blob/main/WORKSHOP.md)
  in the repo.

Putting either here would have felt tidier and been wrong.
