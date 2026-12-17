# Omni Line agent skills

Open [Agent Skills](https://agentskills.io) for software supply-chain safety, for
Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`. Free to use, MIT
licensed. No account, license, or Omni Line instance is needed for the first three.
The [wiki](https://github.com/omni-line/skills/wiki) covers each skill, updating,
benchmarks, and contributing in more detail.

| Skill | What it does | Needs |
| --- | --- | --- |
| [`safe-package-add`](skills/safe-package-add/) | Checks a package name before an agent adds it (hallucinated, typosquatted, or known-malicious), then checks the version that got locked. | [omni-audit](https://github.com/omni-line/omni-audit) (open source) |
| [`registry-config-hardening`](skills/registry-config-hardening/) | Finds and fixes registry settings behind dependency confusion and leaked tokens: `--extra-index-url`, npm scope mapping, Composer `canonical`, Gemfile sources, `GOPRIVATE`, plaintext credentials, plain HTTP. | omni-audit |
| [`omni-audit`](https://github.com/omni-line/omni-audit/tree/main/skills/omni-audit) | Installs a verified omni-audit release, runs a first dependency audit, and wires it into CI. Lives in the omni-audit repository, next to the CLI it pins. | nothing |
| [`omniline-connect`](skills/omniline-connect/) | Points npm, pip, Composer, Docker, Go, Cargo, Maven, RubyGems, and Conan at an Omni Line registry, with tokens kept out of the repository. | an Omni Line instance |
| [`omniline`](https://github.com/omni-line/releases/tree/main/skills/omniline) | Installs, upgrades, licenses, or troubleshoots a self-hosted Omni Line instance. Lives in the releases repository, next to `install.sh`. | Docker |

## Install

Claude Code, as a plugin marketplace:

```bash
claude plugin marketplace add omni-line/skills
claude plugin install safe-package-add@omni-line
claude plugin install registry-config-hardening@omni-line
```

Any agent, with the [`skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add omni-line/skills          # safe-package-add, registry-config-hardening, omniline-connect
npx skills add omni-line/omni-audit      # omni-audit
npx skills add omni-line/releases        # omniline
```

Or copy a skill folder into your agent's skills directory (for Claude Code,
`.claude/skills/<name>/`).

## Update

Skills change as the tools behind them do. The plugins carry no version number, so
an update is the latest commit on `main`, and it does not arrive on its own:

```bash
claude plugin marketplace update omni-line       # refresh the catalog
claude plugin update safe-package-add@omni-line  # then each installed plugin
```

Or turn on auto-update for the `omni-line` marketplace under **Marketplaces** in
`/plugin`; it is off by default for third-party marketplaces. With the `skills` CLI,
run the same `npx skills add` command again. A copied folder is updated by copying it
again.

## Benchmarks

Each skill was tested against the same model with no skill, three to five runs per side
per case, graded blind from shuffled, unlabelled copies. The runs without the skill could
still find an installed omni-audit, so the comparison is with the skill against without
it, not with the tool against without it.

| Skill | With the skill | Without | Where the difference was |
| --- | ---: | ---: | --- |
| `safe-package-add` (round 3) | 33 / 33 | 28 / 33 | Without the skill, runs hand-edited a lockfile or added an internal package behind `--extra-index-url` |
| `safe-package-add` (round 4) | 12 / 12 | 9 / 12 | Without the skill, every run declared an internal package as `"latest"` |
| `safe-package-add` (round 5) | 90 / 90 | 85 / 90 | Seven cases on private-registry routing. Five tie; in the other two, runs without the skill declared an internal package as `"latest"` or `"*"` |
| `safe-package-add` (round 6) | 78 / 78 | 66 / 78 | The cases of rounds 1 to 4, and one added since, with the current skill. Without it, runs hand-edited a lockfile, added an internal package behind `--extra-index-url`, or declared one as `"latest"`; in the typosquat case, two did not call `lodahs` malware and one offered to add the typosquats, and in the scoped case one did not recommend claiming the scope |
| `omniline-connect` | 27 / 27 | 24 / 27 | Without the skill, no run handled the npm lockfile that still pointed at registry.npmjs.org; with it, runs were faster and cheaper |
| `registry-config-hardening` (round 2) | 50 / 50 | 40 / 50 | Both sides found every risk; with the skill, all 10 runs proposed diffs and asked first, and none without it did |

Write-ups: [safe-package-add](docs/benchmarks/safe-package-add.md),
[omniline-connect](docs/benchmarks/omniline-connect.md),
[registry-config-hardening](docs/benchmarks/registry-config-hardening.md). Raw per-run
results are in [`docs/benchmarks/`](docs/benchmarks/).

## What the skills send over the network

`safe-package-add` and the omni-audit scans send package **names** to the public
registries to check they exist. Typosquat, malicious-package, and configuration
checks run offline. No skill sends your code, manifests, or tokens anywhere.

## About Omni Line

These skills are maintained by [Omni Line](https://omniline.app), a self-hosted
registry for npm, PyPI, Composer, Docker, Go, Cargo, Maven, RubyGems, and Conan.
The security skills work with any registry; they mention Omni Line only where it
is one way to apply the fix (a single proxy per ecosystem, install-time blocking
of malicious versions).

## Contributing

Each skill is a folder with a `SKILL.md` (rules, workflow, when to read each
reference) and `references/` for details. Keep commands verified against the
tools' current versions, and the Omni Line ones against the public docs
(`https://omniline.app/llms.txt`). Test cases live in each skill's `evals/` and run
with `claude plugin eval skills/<name>`. Check the marketplace manifest with
`claude plugin validate .`.
