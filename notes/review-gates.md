# Review gates

Some checks can't be passed by fixing code. They need someone other than the author to judge the change. These notes work through the first case, [coupled-tags-lint](../../../cli/coupled-tags-lint)'s lock. From it they derive the roles, kinds of check and triggers a harness needs.

## The case: the COUPLED lock

`.coupled-tags.lock` records each COUPLED group as it was last reviewed:

- its sites and their relations
- the unit on each value
- a fingerprint of each block or file that a structural op (`same-as`, `same-shape`, `subset-of`, `superset-of`) relates

The lint fails when the code differs from the lock: a site added or removed, a relation rewritten, a unit changed, or one structural block edited. `coupled-tags-lint --update` records the groups as they are now. That is the hole: anyone can run it, including an agent that changed one site of a `same-as` group and wants its check to pass.

The lock can't be forged, because CI rebuilds the record from the code and compares the two. It can only be **rubber-stamped**: someone records a group nobody checked.

## Is seeing the change enough for review to catch it?

No. To catch a rubber stamp, review needs three things:

1. **A trigger:** something that sends the change to a reviewer.
2. **The whole group:** every site, including those that didn't change. A missed site is a line that should have changed and didn't, and no diff shows what didn't change.
3. **A judgement:** do the `same-as` blocks still match, do the `same-shape` fields still agree.

The lock's diff gives only the first. An honest update and a rubber stamp rewrite the same lock lines, so their diffs look alike. What tells them apart is whether the group's other sites changed to match, and that is in the code, not the lock. The lock tells the reviewer where to look. The judgement still has to be made against the code.

## Does the generating agent need to be stopped from running `--update`?

It depends on what triggers review:

- **The trigger is "CI fails while the lock differs":** then `--update` removes the trigger, and stopping the generating agent is required. But the only ways to stop it are permission deny rules and hooks, and both leak: `python -m coupled_tags_lint --update` or a script gets past them. It also deadlocks with static-checks. The Stop hook runs `check`, the generating agent can't clear the failure, and after three blocks the turn ends with a warning to the user.
- **The trigger is "the change's diff touches the lock":** for example a CODEOWNERS entry on `.coupled-tags.lock`, or a reviewing agent that runs whenever the lock is in the diff. Then `--update` can't remove the trigger, because running it creates one. Either the generating agent updates the lock, and the lock is in the diff, or it doesn't, and CI fails. Both paths reach a reviewer.

**Decision: trigger on the diff, and let the generating agent run `--update`.** This corrects an earlier proposal to forbid it, with a check mode that only prints a notice and a strict mode for CI.

### Would stopping it give better results, or make review simpler?

Neither:

- **The judgement is the same** whoever writes the lock.
- **What makes review better** is what the reviewer is given: a review packet (below).
- **The one thing stopping it gives** is a record: if only the reviewer writes the lock, the lock's history is a log of reviews. Approvals recorded on the change give the same record.

## Would the same visibility exist without the lock?

Partly. The code diff shows every changed line, including a deleted tag. It doesn't show:

- which group a changed line belongs to, unless the tag happens to be in the hunk's context
- the sites that should have changed and didn't
- a single place to route on: CODEOWNERS works on paths, and a project's couplings are spread across its files

The lock turns "a change to any coupled group, anywhere" into "a change to one path", which path-based routing can catch. That routing is its main value, more than visibility.

A tool that reads diffs, in the style of Google's `LINT.IfChange`, could build the same trigger and packet from the base and head of a change, without a lock. But it only works where there is a base, such as a pull request. The lock also works on a working tree with no base, and in a scheduled run that catches drift from another repository.

The lock's costs:
- merge conflicts in one shared file
- churn when blocks are edited
- rubber stamps, which only routing to a reviewer prevents

## The review packet

Whatever triggers review should hand the reviewer, for each group that changed:

- every site, with its diff, or marked "unchanged"
- the files its `also` notes name, and the sites in other repositories
- what changed in the lock: sites added or removed, relations, units, blocks
- the op, so the reviewer knows what to judge: same code, same fields, or containment

coupled-tags-lint can build this. It knows the groups and the lock; with a base ref it can add the diffs, as a command such as `coupled-tags-lint --review <base>`.

## Check before asking for judgement

Every group a check can settle mechanically is one the reviewer doesn't see, and one where a rubber stamp gains nothing:

- **`same-as` in one language:** compare fingerprints across sites. If they all matched when locked, they must still match. A correct change to every site then passes without review.
- **`subset-of` and `superset-of` between plain lists:** compare the items.
- **What's left for a reviewer:** `same-shape` across languages, sites added or removed, relations rewritten, units changed.

## Kinds of check

Grouped by who can act on the result:

| Kind | Example | Acted on by | Where it runs |
|---|---|---|---|
| Fixes itself | formatting, `ruff --fix` | the tool | `fix`, in the pre-commit hook |
| Feedback | types, lint rules, COUPLED relations, missing `also` files | the generating agent, by changing code | `lint` and `analyze`, in the pre-commit hook; `check` in CI |
| Gate | changes to the COUPLED lock | a reviewer, by judging | triggered by the diff; CI and code owners |

A gate's failure must never be something only the reviewer can clear while sitting in the generating agent's pre-commit hook. Either the generating agent can act on it, as with `--update`, with its result routed to review, or it is left out of the generating agent's checks.

## Roles

- **Generating agent:** writes the change. It sees feedback checks and the gate hook's group listings. It may record the lock. Its goal is a change that passes every feedback check.
- **Reviewing agent:** a fresh context with its own instructions. It doesn't share the generating agent's reasoning, so it doesn't inherit its justifications. It receives the review packet, judges each group, and approves or sends the change back with reasons. It needs read access to the code and write access only to its verdict.
- **Human:** owns the gate's policy, and judges what the reviewing agent escalates.

## Open questions

- **Running the reviewer before a pull request:** what starts the reviewing agent locally? A `Stop` hook that sees the lock in the uncommitted diff? A `review` task?
- **Rejections:** how does a rejection reach the generating agent: as a check failure, a message, or a new task? And how many rounds before it goes to the human?
- **Independence:** should the reviewing agent be a different model, or only a different context and instructions?
- **Other gates:** what else in a codebase needs a judgement rather than a fix? For example public API changes, migrations, new dependencies, loosened check config. Do they share one trigger and packet format?
- **Recording reviews:** in the lock's history, in approvals on the change, or in a file the harness keeps?
- **Lock conflicts:** does the lock need a format that merges cleanly, such as one file per key, or a merge driver that regenerates it?

## Changes this implies for coupled-tags-lint

- **Lock messages:** say the change goes to review. "Change every site so the group holds, then rerun with `--update`; the change to the lock is reviewed."
- **Cross-site checks:** compare `same-as` fingerprints across sites, and compare plain lists for `subset-of` and `superset-of`.
- **Review packets:** build one, `--review <base>`, for the reviewing agent.
- **Code owners:** document a CODEOWNERS entry for `.coupled-tags.lock`.
