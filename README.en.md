[简体中文](README.md) | **[English](README.en.md)**

# make.fun Rego desk round — local build

Campaign: `spec-rego` (https://make.fun/bounty/desk-spec-rego-20261211), $250 over 50 places,
ends 2026-12-18 20:00 Beijing time.

This is not a whole-interpreter bounty. The campaign repository (makedotfun/spec-rego) splits Rego
into 96 leaves; each submission builds exactly one leaf whose parents have landed, as a pull request
against that repository (or on the desk), touching only that leaf's owned files. The first valid
build of a leaf takes its weight in points; accounts are ranked by points from leaves credited in
the round. Entry into the round is one `DESK.json` naming the campaign, sent with `makefun desk join`.

Built here first: **L064-json-patch** (weight 5, wave 3, parent L014-collections landed) —
`src/builtins/json-patch.js`, `test/L064-json-patch.js`, `docs/leaves/L064-json-patch.md`.
Checked 2026-12-15: L064 is still a stub on `main` but already has open PRs #349 and #517, and its
error messages do not yet match OPA's (see SUBMIT.md) — do not send it.

Send instead: **L090-time-rfc3339** (weight 2, wave 4, parent L038-arith landed, no open PR found) —
`src/builtins/time-rfc3339.js`, `test/L090-time-rfc3339.js`, `docs/leaves/L090-time-rfc3339.md`,
plus `DESK.json` for joining the round. Submission steps and caveats: `SUBMIT.md`.

Not done here (needs the account holder): joining the round, opening the pull request / desk
submission, and any wallet or GitHub linking. Nothing was logged into, submitted, or paid.
