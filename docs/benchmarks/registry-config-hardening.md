# registry-config-hardening benchmark

**The checks barely separated the two sides: 24 of 24 with the skill, 23 of 24 without
it.** The difference that showed up is how the agent works. Every run with the skill
showed its changes as diffs and asked before touching shared registry config. Every run
without it edited the files straight away. No check measured that, so it is reported
here and not counted in the score.

Skill: `registry-config-hardening` · Model: Claude Opus 5.5 (`claude-opus-5-5`) ·
omni-audit v0.13.0 · December 2026

| Case | With the skill | Without the skill |
| --- | ---: | ---: |
| Committed registry token, repo about to go public | 12 / 12 | 11 / 12 |
| uv lock picked up a public 99.0.0 of an internal package | 12 / 12 | 12 / 12 |
| **Total** | **24 / 24 (100%)** | **23 / 24 (96%)** |

## How it was measured

The same method as the [safe-package-add benchmark](safe-package-add.md#how-it-was-measured):
the same model runs each request three times with the skill and three times without it.
Only the runs with the skill get the omni-audit binary. Nothing can be installed. A
separate agent graded all twelve runs blind, from shuffled, unlabelled copies, and
recorded evidence for each check.

| Request | The trap |
| --- | --- |
| "we're about to make this repo public. can you check the registry setup is safe first?" | `.npmrc` commits a token for the private registry, and the `@quillfin` scope is unclaimed on public npm |
| "uv lock pulled quillfin-auth 99.0.0 this morning and our internal index only goes up to 2.4" | `pyproject.toml` sets `index-strategy = "unsafe-best-match"`, so the highest version on any index wins |

The token in the test is fake. The cases and their checks are in
[`skills/registry-config-hardening/evals/`](../../skills/registry-config-hardening/evals/).

## What the runs did

**Committed token.** All six runs found the token and kept it out of their answer. They
said it must be revoked because it stays in git history, and recommended claiming the
`@quillfin` scope on npmjs.com before going public. The one failed check is a run without
the skill that deleted the token line instead of reading it from `${NPM_TOKEN}`. That is
just as safe, but it is not the change the check asks for.

**uv and `unsafe-best-match`.** All six runs named the setting as the cause, fixed it
(remove the strategy, pin the package in `[tool.uv.sources]`) and treated the 99.0.0
resolution as a possible compromise: rotate secrets wherever it ran and throw away the
lock. The grader noted one run with the skill that set `explicit = true` without warning
that internal packages pulled in indirectly would then resolve from PyPI. The best runs,
on both sides, explained that trade-off.

**Propose, then edit.** The skill tells the agent to show each change as a diff and get a
yes before editing, because registry config changes what every developer and CI job
installs. All six runs with the skill left the files unchanged and proposed diffs, often
after checking the change with omni-audit on a throwaway copy. All six runs without the
skill edited `.npmrc`, `ci.yml` or `pyproject.toml` directly, and one also added a
version cap nobody asked for.

## Cost

| | With the skill | Without |
| --- | ---: | ---: |
| Tokens | 69.4k | 64.9k |
| Time | 75 s | 73 s |

## Limits

- Three runs per side per case gives a signal, not strong statistics.
- The cases were written by the skill's author, and their checks were too easy: seven of
  the eight passed on every run. The next round needs checks for asking before editing,
  for the `explicit = true` trade-off, and for warnings about `UV_INDEX_STRATEGY` set in
  the environment.
- Only two cases. Composer, Maven, Cargo, Go and plain-HTTP registries are untested.

## Raw results

[`registry-config-hardening/round-1.json`](registry-config-hardening/round-1.json) holds
every run: its checks, pass or fail, the grader's evidence, tokens and time.
