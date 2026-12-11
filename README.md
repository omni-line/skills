# Omni Line agent skills

Open [Agent Skills](https://agentskills.io) for software supply-chain safety, for
Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`. Free to use, MIT
licensed. No account, license, or Omni Line instance is needed for the first three.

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

## Benchmarks

`safe-package-add` was tested against the same model with no skill, over three
rounds of dependency-security cases, graded blind in rounds 2 and 3. With the
revised skill, agents passed 33 of 33 checks, against 28 of 33 without it. The
gap is in what the agent changes: without the skill, runs hand-edited a lockfile
or added an internal package behind `--extra-index-url`.

Read the [write-up](docs/benchmarks/safe-package-add.md) or the
[PDF report](docs/benchmarks/safe-package-add.pdf). Raw per-run results are in
[`docs/benchmarks/safe-package-add/`](docs/benchmarks/safe-package-add/).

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
