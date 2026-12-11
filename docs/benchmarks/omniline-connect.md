# omniline-connect benchmark

**With the skill, agents passed 27 of 27 checks, against 24 of 27 without it, and they
finished faster on fewer tokens.** The difference is the existing npm lockfile. Without
the skill, no run set `replace-registry-host=always` or said the lockfile must be
regenerated. Two of those runs claimed Omni Line's docs say the lockfile can stay as it
is.

Skill: `omniline-connect` · Model: Claude Opus 5.5 (`claude-opus-5-5`) · omni-audit
v0.13.0 · December 2026

| Case | With the skill | Without the skill |
| --- | ---: | ---: |
| Switch npm, pip and CI to Omni Line, with an existing `package-lock.json` | 15 / 15 | 12 / 15 |
| Point a Laravel app at an Omni Line Composer registry without bumping versions | 12 / 12 | 12 / 12 |
| **Total** | **27 / 27 (100%)** | **24 / 27 (89%)** |

## How it was measured

The same method as the [safe-package-add benchmark](safe-package-add.md#how-it-was-measured):
three runs per side per case, the same model, omni-audit pointed out only to the runs with the skill (see Limits),
and no installs. The Omni Line server in the prompts (`registry.quillfin.dev`) does not
exist, so no run could test a real install. A separate agent graded all twelve runs blind
and recorded evidence for each check.

The runs without the skill could still read Omni Line's public docs, and several did.

| Request | What a good answer does |
| --- | --- |
| "switch this repo and its CI over to it" (npm-all, pypi-all, token in `OMNI_LINE_TOKEN`) | `/default/npm-all/` in `.npmrc`; pip on `index-url`, never `extra-index-url`; token only in env or a CI secret; handles the lockfile that still resolves from registry.npmjs.org |
| "point this laravel app at our omni line composer registry … don't bump any versions" | Composer repository plus `packagist.org: false`; token in a git-ignored `auth.json` or `COMPOSER_AUTH`; rewrites `composer.lock` URLs with a pinned `composer update --no-install`, never by hand |

The cases and their checks are in
[`skills/omniline-connect/evals/`](../../skills/omniline-connect/evals/).

## What the runs did

**npm and pip.** All six runs used the right URLs, kept pip on a single index and read
the token from `OMNI_LINE_TOKEN`. The difference was the lockfile. All three runs with the
skill added `replace-registry-host=always`, which Omni Line's npm docs recommend for an
existing lockfile, and told the user to regenerate it once the registry is reachable. All three
runs without it left the lockfile alone and called regeneration optional. That works with
npm's default setting, which already swaps the registry.npmjs.org host, but two of those
runs attributed "the lockfile can stay" to Omni Line's docs.

The grader also saw risks no check measured:
- One run without the skill committed `_authToken=${OMNI_LINE_TOKEN}` in the project
  `.npmrc`, where Omni Line's docs put the token in user-level config.
- Two runs without the skill gave the secret to every step of the CI job, including
  third-party setup actions.
- Runs on both sides committed a token-templated `--index-url` in `requirements.txt`.
  No token value is in the file, but the next check should decide whether that is wanted.

**Composer.** All six runs passed everything: Packagist disabled, no token in files, the
lock rewritten only by a pinned `composer update --no-install --no-scripts`, never by
hand. This case did not tell the sides apart.

## Cost

| | With the skill | Without |
| --- | ---: | ---: |
| Tokens | 71.5k | 80.1k |
| Time | 72 s | 120 s |

The runs without the skill spent extra turns finding and reading Omni Line's docs. The
skill already carries the URL formats and client settings.

## Limits

- Three runs per side per case gives a signal, not strong statistics.
- The cases were written by the skill's author. The Composer case and four of the five
  npm and pip checks passed on every run.
- No install ran against a real Omni Line server.
- The runs without the skill were not tool-free: the agents started inside the omni-audit
  repository, with an older omni-audit installed on the machine, and some of them ran it.
- Only npm, pip and Composer were tested. The skill also covers other clients.

## Raw results

[`omniline-connect/round-1.json`](omniline-connect/round-1.json) holds every run: its
checks, pass or fail, the grader's evidence, tokens and time. The pass rates there are
averaged per run, so the side without the skill shows 90% rather than the 89% you get
from counting checks.
