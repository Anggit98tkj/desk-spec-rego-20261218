[![make.fun · desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/Anggit98tkj/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/Anggit98tkj/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)

# Rego in JavaScript desk round entry

Bounty page: https://make.fun/bounty/desk-spec-rego-20261218

This repository is the entry for the spec-rego desk round opened on Friday 18 December 2026. It holds one
`DESK.json` naming the campaign, beside this README and the root `LICENSE`. The entry itself carries no
implementation. Points in this round come only from leaves of the house design that the campaign desk credits
during the round, so this file sets out the working plan for earning those credits honestly and in order.

## What the campaign is

The campaign rebuilds Rego, the policy language of the Open Policy Agent, in plain JavaScript with no
dependencies and no input or output. The public entry point is `rego({modules, data, input, query, strict})`
in `src/index.js`. It must answer what `opa eval --format json` answers for OPA v1.23.0, as one canonical JSON
text, and errors must throw a `RegoError` carrying OPA's code and message. The house design splits the work
into leaves in `DESIGN.md` and `design/dag.json`. Each leaf is one language construct, one compile check, or
one family of builtins, with a weight, parent leaves, and its own files. A few coupled leaves form a leaf
group that is built in one submission.

## Which leaves earn credit

Credit is mechanical, not a matter of taste. A submission earns its leaf weight only when every hidden case of
that leaf newly passes against outcomes the house computed from OPA v1.23.0, no case the current head already
passed breaks, every parent leaf has landed, every changed file belongs to that leaf or to the shared core,
the code quality gate passes, and the leaf weighs at least 2 points. The first valid build of a leaf by receipt
takes the credit across the whole campaign. A later valid build of the same leaf is a duplicate and scores
nothing, so speed matters only after correctness is real.

The first landing is leaf group G01, the pipeline: the public API, the lexer, the parser, the program, the
evaluation core, and the result set. Those are the only leaves with no parents, so until G01 lands it is the
only work the desk can take. Sending a leaf before its parents land is refused as out of scope and counts as a
refused check, which also shrinks the daily check allowance. The plan is therefore to watch which leaves have
landed and which wave of hidden cases is posted, then pick the heaviest available leaf whose parents are all
landed and whose cases are already posted, preferring leaves that unlock many children.

## Correctness strategy

Each leaf will be built from the campaign repository head current at that moment, replacing only that leaf's
stub files. The semantics to match are OPA v1.23.0 exactly, including the awkward corners: undefined versus
error, strict mode behaviour, canonical ordering of sets and objects in the result text, number formatting,
and the exact code and message of every `RegoError`. Where the design contracts between modules are explicit,
the implementation follows them literally, because later leaves will be built on top of whatever lands.

No case will ever be recognised or special cased. The code must compute OPA's answer for any input of the
leaf's construct, since hidden cases are chosen to separate a correct build from every faulty one the house
tried. Code ported from OPA or another Rego implementation would keep that project's licence notice, but the
preference is an original implementation written from the design and from OPA's documented behaviour.

## Testing approach

Before any submission, the leaf runs locally against the repository's public examples, converted from OPA's
own conformance suite, using `tools/run.mjs`, the same runner the check's first stage uses. That run is free
and starts no check, but it compares nothing by itself, so each example's expected outcome is checked
explicitly. On top of that, fresh cases are written for the leaf's construct and answered with the public OPA
v1.23.0 binary, covering empty and undefined inputs, boundary values, wrong types, and error paths, then the
JavaScript build must reproduce those answers byte for byte in canonical form.

Regression safety is checked by rerunning the public examples for every already landed leaf the change could
touch, because a single broken previously passing case refuses the whole submission. The quality gate is
treated as part of correctness: plain ES modules, relative imports inside `src/` only, no forbidden globals
such as `process`, `eval`, `fetch`, or `Date`, every file at most 300 lines, every function complexity at most
20, no import cycles, no orphan modules, and duplication kept under the limit. Writing small single purpose
functions from the start is cheaper than refactoring after a policy violation refusal.

## Choosing the next leaf

Leaf choice is scored, not guessed. For every leaf whose parents have landed and whose wave is posted, the
working list records its weight, how many unlanded children it unlocks, how many files it owns, and whether
its construct is already exercised by public examples. The next target is the leaf with the best weight per
file that also opens the widest part of the graph, because an early heavy leaf both scores and makes later
leaves submittable, while a light leaf that unlocks nothing can wait until the graph is mostly landed. A leaf
of weight 1 is never sent alone, since the value threshold is 2 points; it goes only inside its leaf group.
Two leaves are never bundled into one submission outside a named group: if both newly pass, the check refuses
the submission as not isolated and neither earns credit.

Timing is part of the choice. Receipt order decides credit, and a submission still being checked holds the
credits of later ones, so a leaf that is ready and locally clean goes out promptly rather than being polished
for style. The opposite error is worse, though: a refused check scores nothing, is shown on the board, and
shrinks the rolling daily check allowance, so a leaf with any known local mismatch stays on the bench until
the mismatch is understood. The allowance is a budget to spend on submissions expected to pass, not a slot
machine.

## Refusals this plan is built to avoid

Each refusal name maps to a concrete guard. `out_of_scope` is avoided by checking landed parents and by
touching only the leaf's own files plus the shared core the design allows. `wrong_output` is avoided by the
regression run over landed leaves before sending. `test_failed` and `not_reproduced` are avoided by treating
partial local agreement with OPA as a stop signal, since the hidden cases are stricter than the public ones.
`policy_violation` is avoided by writing to the quality gate from the first line: short files, small
functions, relative imports only, no forbidden globals, no string literal over 1 KiB, no prototype tricks.
`stale_base` is avoided by rebuilding on the newest head whenever the head has moved any file the submission
touches, instead of resending an old tree and hoping. `run_failed` and `resource_limit` are avoided by
keeping evaluation free of unbounded loops and by testing pathological inputs locally, such as deeply nested
terms and large sets, under a time budget.

## Canonical output details worth care

Because the check compares canonical JSON text, presentation is semantics. Sets and object keys must be
ordered exactly as OPA orders them, numbers must print in OPA's format rather than JavaScript's default where
the two differ, and undefined must stay distinct from an empty result set and from an error. Error cases are
compared by code and message, so a `RegoError` with the right code and a paraphrased message still fails.
For each leaf, the local test set therefore includes at least one case per error the construct can raise, with
the message copied from OPA v1.23.0's own output during testing, and cases where the same policy is
undefined, empty, and erroneous under slightly different inputs, since confusing those three is the classic
Rego implementation bug.

## Order of work in the round

First join the round with this entry. Then check the desk for the campaign head and landed leaves. If G01 has
not landed, it is the target, since nothing else can be credited. Once the pipeline is in, work outward along
the design graph: language constructs and compile checks whose parents are landed, then builtin families,
always one leaf or one leaf group per submission, always built on the latest head so the submission is not
turned away as stale. Each accepted leaf raises the check allowance, and each refusal lowers it, so
submissions go out only when local OPA comparison is clean. Near the deadline, preference shifts to leaves
already built and verified over heavier leaves still being debugged, because a submission received after the
deadline counts in no part of the round, and the six hour final only finishes checks on submissions already
received.

This README claims no results. It is a plan for the round, and any credit will be whatever the desk decides
on its hidden cases against OPA v1.23.0.
