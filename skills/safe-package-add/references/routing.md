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
  `grep -Eo 'https?://[^/" ]+' <lockfile> | sort -u`. A host that is not the public
  registry means a private source is in use, even when its configuration is not
  in the repository.

`omni-audit --agent --only registry_config <repository root>` finds, anywhere in
the repository, the settings that let the public registry win: findings whose
`kind` is `extra_index`, `unsafe_index_strategy`, `non_canonical_repository` or
`multiple_global_sources`. One of them for this ecosystem settles question 2: the
name is reachable. A clean result settles nothing, because a private source that
is configured safely is not a finding.

Three things to keep straight:

- **Private means your organisation can publish there.** A company registry or
  proxy is a private source, even when it also serves public packages. The public
  registry is not, and neither is a public mirror that only repeats it
  (registry.npmmirror.com, a university PyPI mirror), nor a mapping or default
  that points at one of them. A host you cannot place is treated as private.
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
- **Default, only or first**: configuration that makes the private source the
  place every name is looked up, or looked up first. The public registry cannot
  supply a name the private source has, so look the name up (next section) before
  deciding.
- **Public registry can supply it**: the case is "reachable from the public
  registry". A configuration that fits none of the three lists is also reachable,
  because you cannot tell.
- **Fix to offer**: what pins the name.

A dependency you are about to add has no line of its own yet, so nothing pins it.
Where the pin is written on the dependency (uv, Poetry, Pipenv, Cargo, Bundler),
adding it pinned is the fix to offer.

## Looking a name up on the private source

For a "default, only or first" setup, ask the package manager, which already knows
the private source and its credentials. Use the lookup command in the entry, or
install the package and read its new lockfile entry: the resolved URL or source
must be on the private host.

- **It is there.** The case is "routed only to a private registry".
- **Not found, or resolved from the public registry.** The private source does not
  have it. Do not add the name: tell the user it is on neither registry and ask
  what they meant.
- **Authentication or network error.** You could not look it up. Do not add the
  name yet: say so, and ask the user to confirm the package exists on the private
  source.

If you looked the name up by installing it, undo what the install wrote unless the
name is there.

## npm and pnpm

- **Settings.** `.npmrc` at the project root (in a workspace, the workspace root),
  `~/.npmrc`, and `npm_config_*` environment variables. pnpm reads registry
  settings from the same `.npmrc` files and can also hold them in
  `pnpm-workspace.yaml` (`registry`, `registries`). Print them with
  `npm config get registry` and `npm config get @<scope>:registry`
  (`pnpm config get ...` for pnpm).
- **Pinned.** The name's scope is mapped to a private registry
  (`@acme:registry=https://npm.internal.example.com/`). A scope points to exactly
  one registry.
- **Default, only or first.** The default `registry` is private, and the name is
  unscoped or its scope has no mapping of its own. Look it up with
  `npm view <name> version` (`pnpm view <name> version`).
- **Public registry can supply it.** The default registry is public and the name
  is unscoped, or its scope has no mapping, whatever other scopes are mapped. Or
  the name's scope is mapped to the public registry (registry.npmjs.org,
  registry.yarnpkg.com).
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

With those settings, the three lists are the same as npm's. The fix to offer is an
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
- **Pinned.** Never.
- **Default, only or first.** Every index pip is given is private. The usual shape
  is one private `index-url` and no extra index. Look a name up with
  `pip download --no-deps -d "$(mktemp -d)" <name>`, adding `--index-url <url>`
  when the index is set in a requirements file: pip reads those lines only from a
  file passed with `-r`.
- **Public registry can supply it.** pypi.org is one of the indexes: a private
  `--extra-index-url` beside the default index, or a private `--index-url` with
  pypi.org as the extra one.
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
- **Default, only or first.** A private index has `default = true`, which removes
  PyPI, and no other index is public. Or a private index is defined before PyPI,
  is not `explicit`, and the strategy is the default: a package the private index
  has is never taken from PyPI, and a name it does not have falls through to PyPI.
  Look a name up by adding it with `uv add <name>` and reading its `source` in
  `uv.lock`.
- **Public registry can supply it.** `index-strategy` (or `UV_INDEX_STRATEGY`) is
  `unsafe-first-match` or `unsafe-best-match`. Or the only private index is
  `explicit = true` and this package is not pinned to it, so uv looks for it on
  PyPI.
- **Fix to offer.** Pinning the package in `[tool.uv.sources]` and marking the
  index `explicit = true`. `uv add <name> --index <index>=<url>` writes the pin.

A requirements file with `--extra-index-url` gets uv's order only under `uv pip`.
Read by pip, the same file is reachable.

## Poetry

- **Settings.** `[[tool.poetry.source]]` in `pyproject.toml` (`poetry source show`
  lists them), and `source = "<name>"` on a dependency.
- **Pinned.** The dependency names a private source,
  `<name> = { version = "...", source = "internal" }`. It is then the only source
  Poetry considers for that package.
- **Default, only or first.** None to rely on. Whether PyPI is searched beside a
  private `primary` source depends on the declared sources and the Poetry version.
- **Public registry can supply it.** The dependency names no source. Poetry then
  searches every `primary` source, a `supplemental` source only when the primary
  ones have nothing compatible (so a public package with the same name wins), and
  an `explicit` source never.
- **Fix to offer.** `poetry add <name> --source <source>`, with the source set to
  `priority = "explicit"`.

## Pipenv

Since 2022.3.23, Pipenv maps each package to a single index.

- **Settings.** `[[source]]` entries and the `[pipenv]` section in `Pipfile`.
- **Pinned.** The package names a private source,
  `<name> = { version = "*", index = "internal" }`.
- **Default, only or first.** PyPI is not among the `[[source]]` entries, so the
  default index is private. Look a name up by installing it and reading its `index`
  in `Pipfile.lock`.
- **Public registry can supply it.** The package has no `index` and PyPI is a
  source: it comes from the default index, PyPI. Or `[pipenv]` sets
  `install_search_all_sources = true`, which makes installs search every source.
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
  used.
- **Pinned.** None: `only` and `exclude` choose which names a repository is used
  for, and Packagist stays last in line unless it is disabled.
- **Default, only or first.** Packagist is disabled (`{"packagist.org": false}`).
  Or a private repository is listed, does not set `"canonical": false`, and its
  `only` and `exclude` filters do not leave the name out. Look a name up with
  `composer show -a <vendor>/<name>`, which shows where it resolves from.
- **Public registry can supply it.** The private repository sets
  `"canonical": false`. Or its `only` does not cover the name, or its `exclude`
  does, so Composer skips it for this name.
- **Fix to offer.** Removing `"canonical": false`, an `only` entry for the internal
  vendor on the private repository, and claiming the vendor on Packagist.

## Cargo

Each dependency is looked up in one registry: the one it names, or crates.io.

- **Settings.** `[registries]` in `.cargo/config.toml` (the project folder, every
  parent, and `$CARGO_HOME`), `CARGO_REGISTRIES_<NAME>_INDEX`, and the dependency's
  line in `Cargo.toml`.
- **Pinned.** The dependency names a private registry:
  `<name> = { version = "...", registry = "internal" }`.
- **Default, only or first.** None. `[source.crates-io] replace-with` points
  crates.io at a mirror of it and does not make a name private.
- **Public registry can supply it.** The dependency has no `registry` key. Cargo
  then asks crates.io, even when the project defines private registries.
- **Fix to offer.** `registry = "<name>"` on the dependency.

## Bundler

- **Settings.** `source` lines and blocks in the `Gemfile`.
- **Pinned.** The gem is declared inside a `source "<private>" do ... end` block,
  or with `source: "<private>"`. Bundler ignores the global source for it, and does
  not install it if that source lacks it.
- **Default, only or first.** The only global source is private and there is no
  public one. Look a name up by installing it and reading which `remote:` section
  of `Gemfile.lock` lists it.
- **Public registry can supply it.** The gem is declared outside every block while
  the global source is rubygems.org. Or the `Gemfile` has more than one global
  `source` line, which Bundler deprecates: a gem can then come from any of them.
- **Fix to offer.** Moving the gem into the private source's block.

## Anything else

Maven, Go, Conan, Docker and any setup not described above have no entry here, so
you cannot tell: the name is reachable. Hold and ask. The fix to offer is whatever
makes the private source the only place this name can come from, or claiming the
name publicly.
