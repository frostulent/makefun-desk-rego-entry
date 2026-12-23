**[简体中文](README.md)** | [English](README.en.md)

# make.fun Rego desk 轮次 — 本地构建

活动：`spec-rego`（https://make.fun/bounty/desk-spec-rego-20261211），$250 分 50 个名额，2026-12-18 20:00 北京时间截止。

这不是整解释器赏金。活动仓库（makedotfun/spec-rego）把 Rego 拆成 96 个叶子；每次提交只构建一个父叶子已落地的叶子，以对该仓库的 pull request（或 desk 提交）形式，只动该叶子自有文件。某叶子的第一个有效构建拿走其权重分；账号按本轮记名叶子总分排名。参加本轮只需一份写明活动的 `DESK.json`，用 `makefun desk join` 发送。

这里先构建的：**L064-json-patch**（权重 5，wave 3，父 L014-collections 已落地）——`src/builtins/json-patch.js`、`test/L064-json-patch.js`、`docs/leaves/L064-json-patch.md`。2026-12-15 核查：L064 在 `main` 上仍是桩，但已有开放 PR #349 和 #517，且错误信息与 OPA 尚不一致（见 SUBMIT.md）——不要发它。

改发：**L090-time-rfc3339**（权重 2，wave 4，父 L038-arith 已落地，未发现开放 PR）——`src/builtins/time-rfc3339.js`、`test/L090-time-rfc3339.js`、`docs/leaves/L090-time-rfc3339.md`，外加参加本轮的 `DESK.json`。提交步骤与注意事项：`SUBMIT.md`。

这里未做（需账号本人）：参加本轮、开 pull request / desk 提交、任何钱包或 GitHub 绑定。没有登录、提交或付款过任何东西。
