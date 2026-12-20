# wp-plugin-ci

Reusable GitHub Actions workflows for WordPress plugins: PHP lint, the
official [Plugin Check](https://wordpress.org/plugins/plugin-check/) and
release packaging.

They can be called from any repository (public or private, personal account or
organization) because this repository is public.

## Workflows

| Workflow | What it does |
| --- | --- |
| `php-lint.yml` | `php -l` on every PHP file, against several PHP versions |
| `plugin-check.yml` | Builds the distributable package with `git archive`, runs Plugin Check on it and uploads the package as an artifact (kept 7 days) |
| `release.yml` | On a `vX.Y.Z` tag: checks that the tag matches the plugin header `Version` and the readme `Stable tag`, builds `<slug>.zip` and publishes a GitHub release |

## Usage in a plugin

### 1. Add `export-ignore` rules

The package is built with `git archive`, so everything that must not ship
with the plugin has to be listed in `.gitattributes`:

```gitattributes
* text=auto eol=lf

/.github        export-ignore
/.gitattributes export-ignore
/.gitignore     export-ignore
/README.md      export-ignore
```

### 2. Add a single caller workflow

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
  workflow_dispatch:

jobs:
  lint:
    uses: Alex5060/wp-plugin-ci/.github/workflows/php-lint.yml@v1

  plugin-check:
    uses: Alex5060/wp-plugin-ci/.github/workflows/plugin-check.yml@v1

  release:
    needs: [lint, plugin-check]
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: write
    uses: Alex5060/wp-plugin-ci/.github/workflows/release.yml@v1
```

### 3. Release a version

1. Bump `Version:` in the main plugin file and `Stable tag:` in `readme.txt`.
2. Commit, then tag and push:

   ```bash
   git tag v1.2.0
   git push origin v1.2.0
   ```

3. Lint and Plugin Check run first; if they pass, the release with the zip is
   published.

## Inputs

### `php-lint.yml`

| Input | Default | Purpose |
| --- | --- | --- |
| `php-versions` | `["7.4", "8.1", "8.3"]` | JSON array of PHP versions |

### `plugin-check.yml`

| Input | Default | Purpose |
| --- | --- | --- |
| `slug` | repository name | Plugin slug (name of the folder in the package) |
| `categories` | all | Comma-separated Plugin Check categories |
| `exclude-checks` | none | Comma-separated checks to exclude |
| `ignore-warnings` | `false` | Do not report warnings |
| `strict` | `false` | Treat warnings as errors |
| `wp-version` | `latest` | WordPress version used for runtime checks |

For a private plugin that will never be published on WordPress.org, the
directory-specific rules can be skipped:

```yaml
  plugin-check:
    uses: Alex5060/wp-plugin-ci/.github/workflows/plugin-check.yml@v1
    with:
      categories: security,performance,accessibility,general
```

Run `wp plugin list-check-categories` with Plugin Check installed to see the
available categories.

### `release.yml`

| Input | Default | Purpose |
| --- | --- | --- |
| `slug` | repository name | Plugin slug (folder name inside the zip) |
| `main-file` | `<slug>.php` | File holding the plugin header |

## Versioning of this repository

Callers reference a major tag (`@v1`). Breaking changes go into a new major
tag (`v2`) so existing plugins keep working until they are migrated.

## License

GPL-2.0-or-later.
