# Where a name is installed from

Read this as soon as a name is `unclaimed` and you find or suspect a private
registry in the project. For each package manager it says where the registry
settings live, what decides whether the public registry can supply a name, and how
to look a name up. The cases, and what to do in each, are in "Unclaimed names" in
`SKILL.md`.

## Find the configuration in effect

A private source counts for question 1 wherever it is set, so look in all of these:

- **Files up the tree.** The manifest, the configuration files beside it, and
  those in every parent folder up to the repository root. In a monorepo they are
  usually at the root, above the package you are editing.
- **The package manager's answer.** Where a command prints the value in effect
  (listed per tool below), run it from the manifest's folder. It includes
  user-level files and environment variables, which are not in the repository.
- **Install commands.** Dockerfiles, CI workflows, Makefiles and scripts that pass
  an index or registry flag when they install this project.
- **The lockfile.** List the hosts in its resolved URLs with
  `grep -Eo 'https?://[^/" ]+' <lockfile> | sort -u`. A package registry or index
  host that is neither a public registry nor a public mirror means a private
  source is in use, even when its configuration is not in the repository.
  - Public registries:
    - npm, pnpm, Yarn: registry.npmjs.org, registry.yarnpkg.com
    - PyPI: pypi.org, files.pythonhosted.org
    - Composer: repo.packagist.org, packagist.org
    - Cargo: index.crates.io, static.crates.io, and the crates.io index on
      github.com
    - RubyGems: rubygems.org, index.rubygems.org
  - Public mirrors: see "Private means your organisation can publish there" below.
  - Code hosts serve git dependencies and Composer archives: github.com,
    codeload.github.com, api.github.com, bitbucket.org, and gitlab.com for
    repository and archive URLs. They are not registries and are not a private
    source. Match the host exactly: a package registry on a code host's domain is
    a private source (npm.pkg.github.com, or a gitlab.com URL with `/packages/` in
    its path).

`omni-audit --agent --only registry_config <repository root>` finds, anywhere in
the repository, the settings that can let the public registry win: findings whose
`kind` is `extra_index`, `unsafe_index_strategy`, `non_canonical_repository` or
`multiple_global_sources`. Read the setting a finding points at against the entry
below: when a public source is among the ones it combines, the name is reachable.
A clean result settles nothing, because a private source that is configured safely
is not a finding.

Three things to keep straight:

- **Private means your organisation can publish there.** A company registry or
  proxy is a private source, even when it also serves public packages. The public
  registry is not, and neither is a public mirror of it, nor a mapping or default
  that points at one of them. A public mirror is run by someone else (a cloud
  provider, a university, a community) for anyone to use, and only repeats the
  public registry: registry.npmmirror.com, pypi.tuna.tsinghua.edu.cn,
  mirrors.aliyun.com, mirrors.ustc.edu.cn, gems.ruby-china.com. This holds
  wherever the host shows up, the lockfile included. In the entries below,
  "public" covers the public registry and its public mirrors. A host you cannot
  place is treated as private for question 1. For question 2, see "Reading the
  entries": if it is a host that can supply the name, the name is reachable.
- **The tool that installs decides.** For question 2, read the settings of the
  package manager the project really uses. Yarn 2 and later ignores `.npmrc`. A
  `requirements.txt` is read by pip unless the project only ever installs with uv.
  A mapping in a file the package manager ignores still counts for question 1,
  and pins nothing for question 2.
- **This machine is not every machine.** A setting that exists only in a
  user-level file or an environment variable is a private source for question 1.
  For question 2 it does not count: it routes the name on this machine, but not on
  a teammate's or in CI. The name is reachable. Say that the setting is only on
  this machine, and offer to put it in a file committed with the project.

## Reading the entries

- **Settings**: where to look, and the command that prints the value in effect.
- **Pinned**: configuration, committed with the project, that names this package
  or its scope and sends it to the private source. The public registry is never
  asked for it. The case is "routed only to a private registry".
- **Default or only**: configuration that makes the private source the one place
  this name is looked up. The public registry is not in line for it. Look the name
  up (next section) before adding it.
- **Tried first**: configuration that puts the private source ahead of the public
  registry, which is still in line. The public registry cannot supply a name the
  private source has, and can supply one it does not have. Look the name up.
- **Public registry can supply it**: the case is "reachable from the public
  registry". A configuration that fits none of the lists is also reachable,
  because you cannot tell.
- **Fix to offer**: what pins the name.

An entry that a package manager does not have is left out.

Before matching the entries, place every host that can supply the name as private
or public. If one cannot be placed, stop: no entry applies, and the name is
reachable. Say which host you could not place, and ask whether the organisation
can publish there.

Where the pin is written on the dependency (uv, Poetry, Pipenv, Cargo, Bundler), a
dependency you are about to add has no line of its own yet, so nothing pins it:
adding it pinned is the fix to offer. If the user asked for a source on the new
line, read the dependency as that line would be written.

## Looking a name up on the private source

For a "default or only" or "tried first" setup, ask the package manager, which
already knows the private source and its credentials. Use the lookup command in
the entry, or install the package and read its new lockfile entry: the resolved
URL or source must be on the private host.

- **It is there.** The case is "routed only to a private registry".
- **Not found, or resolved from the public registry.** The private source does not
  have it.
  - Default or only: do not add the name. Tell the user it is on neither registry
    and ask what they meant, naming the typosquat suggestion if there is one.
  - Tried first: the public registry is next in line, so the case is "reachable
    from the public registry".
- **Authentication or network error.** You could not look it up.
  - Default or only: do not add the name yet. Say so, and ask the user to confirm
    the package exists on the private source, naming the typosquat suggestion if
    there is one.
  - Tried first: you cannot tell, so the case is "reachable from the public
    registry".

If you looked the name up by installing it, undo what the install wrote unless the
name is there.

## npm and pnpm

- **Settings.** `.npmrc` at the project root (in a workspace, the workspace root),
  `~/.npmrc`, and `npm_config_*` environment variables. pnpm reads registry
  settings from the same `.npmrc` files and can also hold them in
  `pnpm-workspace.yaml` (`registry`, `registries`). Print them with
  `npm config get registry` and `npm config get @<scope>:registry`
  (`pnpm config get ...` for pnpm). Unset, the default registry is
  registry.npmjs.org.
- **Pinned.** The name's scope is mapped to a private registry
  (`@acme:registry=https://npm.internal.example.com/`). A scope points to exactly
  one registry.
- **Default or only.** The default `registry` is private and no scope mapping
  applies to the name: it is unscoped, or its own scope is not mapped. Look it up
  with `npm view <name> version` (`pnpm view <name> version`).
- **Public registry can supply it.** One of two setups. The default registry is
  public and no scope mapping applies to the name, whatever other scopes are
  mapped. Or the name's own scope is mapped to the public registry
  (registry.npmjs.org, registry.yarnpkg.com), whatever the default is.
- **Fix to offer.** Mapping the name's scope to the private registry in the
  project's `.npmrc`, which also means changing a mapping that points at the
  public registry if the scope is internal. An unscoped internal name cannot be
  pinned on its own: publish it under a scope, or send every install through one
  registry that serves internal and public packages.

`publishConfig.registry` in `package.json` is used when publishing, never when
installing. It shows that a private registry exists, so it counts for question 1,
and it pins nothing for question 2.

## Yarn

`packageManager` in `package.json` names the Yarn version in use (`yarn@4.1.0`).

- **Yarn 2 and later.** Settings come only from `.yarnrc.yml` (project root and
  parent folders) and `YARN_*` environment variables such as
  `YARN_NPM_REGISTRY_SERVER`. `.npmrc` is ignored: a registry or scope mapping
  written only there pins nothing, and the name is reachable until the mapping is
  in `.yarnrc.yml`. The default registry is `npmRegistryServer`
  (registry.yarnpkg.com when unset) and a scope is mapped with
  `npmScopes.<scope>.npmRegistryServer`. Print them with
  `yarn config get npmRegistryServer` and
  `yarn config get 'npmScopes["<scope>"].npmRegistryServer'`. Look a name up with
  `yarn npm info <name>`.
- **Yarn 1.** Settings come from `.yarnrc` files, merged up the file tree, and from
  npm's configuration, `.npmrc` included. `yarn config list` prints both. Look a
  name up with `yarn info <name> version`.

With those settings, the entries are the same as npm's. The fix to offer is an
`npmScopes` entry in `.yarnrc.yml` for Yarn 2 and later, and a scope mapping in
`.npmrc` for Yarn 1.

## pip

pip has no priority between indexes and cannot pin one package to one index. It
collects candidates from every index it is given and installs the best version.

- **Settings.** `--index-url` (`-i`), `--extra-index-url` and `--find-links` lines
  in requirements files, including the files they pull in with `-r`. `pip.conf` or
  `pip.ini` at the global, user and virtual-environment level, plus the file named
  by `PIP_CONFIG_FILE`. `PIP_INDEX_URL` and `PIP_EXTRA_INDEX_URL`. The same flags
  on `pip install` lines in Dockerfiles and CI. `pip config list` prints the active
  configuration.
- **Default or only.** Every index pip is given is private. The usual shape
  is one private `index-url` and no extra index. Look a name up with
  `pip download --no-deps -d "$(mktemp -d)" <name>`, adding `--index-url <url>`
  when the index is set in a requirements file: pip reads those lines only from a
  file passed with `-r`.
- **Public registry can supply it.** A public index is one of the indexes pip is
  given. For example, a private `--extra-index-url` with no `--index-url`, which
  leaves PyPI as the index, or a private `--index-url` with a public extra index.
- **Fix to offer.** One index that serves internal and public packages, as the
  only index; or registering the name on PyPI.

## uv

uv searches indexes in the order they are defined, PyPI last. By default
(`index-strategy = "first-index"`) it takes a package only from the first index
that has it. uv does not read `pip.conf` or `PIP_*` variables.

- **Settings.** `[[tool.uv.index]]`, `[tool.uv.sources]` and `index-strategy` in
  `pyproject.toml`. `uv.toml` in the project, a parent folder, `~/.config/uv/` or
  `/etc/uv/`. `UV_INDEX`, `UV_DEFAULT_INDEX` and `UV_INDEX_STRATEGY` (older names:
  `UV_EXTRA_INDEX_URL`, `UV_INDEX_URL`).
- **Pinned.** `[tool.uv.sources]` has `<name> = { index = "<private>" }`. uv then
  downloads the package from no other index.
- **Default or only.** PyPI is removed by an index with `default = true`, every
  index is private, and at least one is not `explicit`: an unpinned name is looked
  up only on private indexes.
- **Tried first.** PyPI is still an index, a private index that is not `explicit`
  is defined before it, and the strategy is the default: a package the private
  index has is never taken from PyPI, and a name it does not have falls through to
  PyPI.
- **Lookup.** Add the package with `uv add <name>` and read its `source` in
  `uv.lock`.
- **Public registry can supply it.** PyPI is still an index, and one of these
  holds: `index-strategy` (or `UV_INDEX_STRATEGY`) is `unsafe-first-match` or
  `unsafe-best-match`; every private index is `explicit = true` and this package
  is not pinned, so uv looks for it on PyPI; or PyPI is defined before the private
  index.
- When PyPI is removed and every index is `explicit = true`, an unpinned name
  resolves from no index. The usual shape is a single index with both
  `default = true` and `explicit = true`: uv treats it as explicit and still
  removes PyPI. The setup fits none of the labels, so hold the name as for
  reachable, but say that it cannot be installed until it is pinned, and offer the
  pin. Do not look it up unpinned: that fails even when the index has it.
- **Fix to offer.** Pinning the package in `[tool.uv.sources]` and marking the
  index `explicit = true`. `uv add <name> --index <index>=<url>` writes the pin.

A requirements file with `--extra-index-url` gets uv's order only under `uv pip`.
Read by pip, the same file is reachable.

## Poetry

For a dependency that names no source, Poetry searches in two steps:

1. Together, all of them every time: every `primary` source (a source that sets no
   priority is `primary`), every source with the older `default` or `secondary`
   priority, and PyPI when it is implicit and not disabled.
2. Only when step 1 finds nothing compatible: the `supplemental` sources, one at a
   time, in the order they appear in `pyproject.toml`. Poetry searches no further
   `supplemental` source once one of them has returned packages.

It never searches an `explicit` source for such a dependency.

PyPI is implicit when it is not declared as a source. Declared, it acts with the
priority it is given, `explicit` included. Implicit, it is in step 1 unless
something disables it: a source with `priority = "default"`, or, from Poetry 1.8, a
`primary` source. If that hinges on the version and you cannot tell which Poetry
installs the project, count the implicit PyPI as in step 1.

List what is searched for the dependency: the sources in step 1, the implicit PyPI
if it is in step 1, and the `supplemental` sources. Place each as private or
public; the implicit PyPI is public. Then read the entries:

- **Settings.** `[[tool.poetry.source]]` in `pyproject.toml` (`poetry source show`
  lists them), and `source = "<name>"` on a dependency. `poetry --version` prints
  the version.
- **Pinned.** The dependency names a private source,
  `<name> = { version = "...", source = "internal" }`. It is then the only source
  Poetry considers for that package.
- **Default or only.** The dependency names no source, the list is not empty, and
  everything in it is private.
- **Tried first.** The dependency names no source, nothing public is in step 1, a
  public index is `supplemental`, and a private source is searched before the
  first public one: in step 1, or as a `supplemental` listed earlier. Poetry
  reaches the public index only when the sources before it have nothing
  compatible, so it can still supply a version they lack. When the lookup finds
  the name, add it with `--source <source>` and say so: the pin keeps the public
  index out for good.
- **Lookup.** `poetry add --dry-run <name>`. The name is unclaimed publicly, so it
  resolves only if a private source has it.
- **Public registry can supply it.** The dependency names no source, and one of
  two setups. Something public is in step 1, whatever else is there: a public
  index declared as `primary`, `default` or `secondary`, or the implicit PyPI. Or
  step 1 is empty and the first `supplemental` listed is public.
- When the list is empty (PyPI is declared `explicit` and so is every other
  source), a dependency that names no source resolves from nowhere. The setup fits
  none of the labels: hold the name as for reachable, but say that it cannot be
  installed until it is pinned, and offer the pin. Do not look it up unpinned.
- **Fix to offer.** `poetry add <name> --source <source>`, with the source set to
  `priority = "explicit"`.

## Pipenv

Since 2022.3.23, Pipenv maps each package to a single index.

- **Settings.** `[[source]]` entries and the `[pipenv]` section in `Pipfile`.
- **Pinned.** The package names a private source,
  `<name> = { version = "*", index = "internal" }`, and
  `install_search_all_sources` is not set.
- **Default or only.** The package names no `index`, the default source (the first
  `[[source]]` entry) is private, and `install_search_all_sources` is not set. Look
  a name up by installing it and reading its `index` in `Pipfile.lock`.
- **Public registry can supply it.** One of two setups. The package names no
  `index` and the first `[[source]]` entry is public. Or `[pipenv]` sets
  `install_search_all_sources = true`, which makes installs search every source,
  whatever the package names.
- **Fix to offer.** `pipenv install <name> --index=<source>`, and removing
  `install_search_all_sources`.

## Composer

Composer tries repositories from top to bottom, and Packagist last. In Composer 2
every repository is canonical unless it says otherwise: Composer stops at the first
repository that contains the package. `only` and `exclude` on a repository limit
which names it is used for; they do not stop Packagist from supplying a name the
repository does not contain.

- **Settings.** `repositories` in the root `composer.json`, merged with the global
  `config.json` in `COMPOSER_HOME`. Repositories declared by dependencies are not
  used. A `vcs`, `path`, `package` or `artifact` repository holds single packages,
  not a registry: in both questions it counts only for a name it holds, and for
  that name it reads like a private repository in the entries below.
- **Default or only.** Packagist cannot supply the name: it is disabled
  (`{"packagist.org": false}`), or it is declared again with an `exclude` that
  covers the name. The name can only come from the other repositories.
- **Tried first.** Packagist can supply the name, and a private repository is
  listed that does not set `"canonical": false` and whose `only` and `exclude`
  filters do not leave the name out. If that repository does not contain the
  package, Composer goes on to Packagist.
- **Lookup.** `composer show -a <vendor>/<name>` shows where the name resolves
  from.
- **Public registry can supply it.** One of two setups, both with Packagist able
  to supply the name. The private repository sets `"canonical": false`. Or its
  filters leave the name out: `only` does not cover it, or `exclude` does.
- **Fix to offer.** Removing `"canonical": false` where it is set. Then keeping
  Packagist away from the internal vendor, since an `only` on the private
  repository does not do that. One of:
  - declaring Packagist again with an `exclude` for the vendor, which keeps it for
    public packages and replaces the default entry:

    ```json
    {
      "type": "composer",
      "url": "https://repo.packagist.org",
      "exclude": ["<vendor>/*"]
    }
    ```

  - claiming the vendor on Packagist;
  - disabling Packagist, when the private repository also serves the public
    packages the project needs.

## Cargo

Each dependency is looked up in one registry: the one it names, or crates.io. A
`replace-with` on `[source.crates-io]` swaps crates.io for another source, and
Cargo then asks that source.

- **Settings.** `[registries]` and `[source.<name>]` (with `replace-with`) in
  `.cargo/config.toml` (the project folder, every parent, and `$CARGO_HOME`),
  `CARGO_REGISTRIES_<NAME>_INDEX`, and the dependency's line in `Cargo.toml`.
- A `replace-with` is a private source when it points at a registry or proxy your
  organisation can publish to. It is not one when it points at a public mirror of
  crates.io, or at a vendored copy (`directory` or `local-registry`).
- **Pinned.** The dependency names a private registry:
  `<name> = { version = "...", registry = "internal" }`.
- **Default or only.** The dependency has no `registry` key, and crates.io is
  replaced by a private source. Cargo asks that source and never crates.io. Cargo
  expects a replacement to hold only what crates.io holds and gives no lookup to
  rely on, so treat the name as one you cannot look up: ask the user to confirm
  that it exists there.
- **Public registry can supply it.** The dependency has no `registry` key, and
  crates.io is not replaced, or is replaced by a public mirror or a vendored copy.
  Cargo then asks crates.io or that copy of it, even when the project defines
  private registries.
- **Fix to offer.** `registry = "<name>"` on the dependency, with the registry
  declared in `[registries]`. Cargo's documentation says source replacement is not
  meant for a private registry.

## Bundler

A gem that names no source can come from any source in the `Gemfile`. Bundler
documents that a source named by a `source` block or a `source:` option is also
available to gems that name none. Several top-level `source` lines, which Bundler
deprecates, work the same way.

- **Settings.** Top-level `source` lines, `source` blocks and `source:` options in
  the `Gemfile`. Collect the hosts of all three.
- **Pinned.** The gem is declared inside a `source "<private>" do ... end` block,
  or with `source: "<private>"`. Bundler ignores the global source for it, and does
  not install it if that source lacks it.
- **Default or only.** The gem is outside every `source` block, has no `source:`
  option, and every source in the `Gemfile` is known to be private, wherever it is
  named. Look a name up by installing it and reading which `remote:` section of
  `Gemfile.lock` lists it.
- **Public registry can supply it.** One of two setups. The gem is outside every
  `source` block, has no `source:` option, and at least one source in the
  `Gemfile` is public, wherever it is named. Or the gem's own block or `source:`
  option names a public source.
- **Fix to offer.** Declaring the gem inside a `source "<private>" do ... end`
  block, or with `source: "<private>"`.

## Anything else

Maven, Go, Conan, Docker and any setup not described above have no entry here, so
you cannot tell: the name is reachable. Hold and ask. The fix to offer is whatever
makes the private source the only place this name can come from, or claiming the
name publicly.
