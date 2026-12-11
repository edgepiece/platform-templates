# platform-templates

Shared CI/CD templates for Edgepiece repositories. Product repositories call these templates instead of keeping their own copies of pipeline logic.

## Composition layers

| Layer | Purpose | Mechanism | Location |
|---|---|---|---|
| 1. Step | One task, such as restore, build or test | Composite action | `<domain>/<task>/action.yml` |
| 2. Pipeline stage | The steps a stage runs and their order | Reusable workflow | `.github/workflows/<name>.yml` |
| 3. Consumer | One call per stage, with a few inputs | The consuming repo's workflow | Consuming repo |

- Consumers call layer 2. A change to a stage is made once here and reaches each consumer when it moves to the new version.
- Layer 1 actions remain callable for repositories whose needs a stage does not cover.
- A layer 1 action is created when a task is reused or carries its own scripts or configuration. Otherwise the step stays in the stage.
- Stage inputs are kept few.

## Repository layout

- `.github/workflows/self-ci.yml` is this repository's own pipeline. Every other file in `.github/workflows/` is a template (`on: workflow_call`). GitHub does not allow subfolders there.
- Templates are named by what they do, with the domain first where there is one: `pr-title.yml`, `dotnet-build.yml`.
- Composite actions and the files they need live together in domain folders, such as `dotnet/` or `terraform/`.

## Templates

| Template | Purpose | Required permissions |
|---|---|---|
| [`pr-title.yml`](.github/workflows/pr-title.yml) | Fails a pull request whose title is not a conventional commit | None |
| [`release-dry-run.yml`](.github/workflows/release-dry-run.yml) | Pull request gate: checks release notes render and runs semantic-release without publishing. Skipped for fork pull requests. | `contents: write` |
| [`release.yml`](.github/workflows/release.yml) | Publishes a release from commits on `main` | `contents: write` |
| [`pre-commit.yml`](.github/workflows/pre-commit.yml) | Runs the calling repository's pre-commit config on all files. Checks only: it never commits fixes. | `contents: read` |

The release templates bring their own tooling (`release/semantic-release/`), so a consumer carries no release configuration, `package.json` or lockfile. Each template checks out this repository at its own version (`job.workflow_sha`) and runs the action from that checkout. The consumer needs the PR title template in place, because releases are computed from pull request titles.

## Pre-commit hooks

`.pre-commit-hooks.yaml` defines hooks that a consumer lists in its own `.pre-commit-config.yaml` at an exact release tag. pre-commit has no config inheritance, so each repository keeps its own config file, and the hook definitions are central.

| Hook | Applies to | Pinned by |
|---|---|---|
| `hadolint` | Dockerfiles | Image digest |
| `actionlint` | `.github/workflows/` | Image digest |

Hooks run on staged files at commit time, in the author's name. The `pre-commit.yml` template runs the same config on all files and only checks. Fixes are made locally, never by CI.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: <sha> # v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
  - repo: https://github.com/edgepiece/platform-templates
    rev: vX.Y.Z
    hooks:
      - id: hadolint
      - id: actionlint
```

## Calling a template

Pin to an exact release tag. Branch names and floating tags such as `v1` are not used.

```yaml
name: PR title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions: {}

jobs:
  pr-title:
    uses: edgepiece/platform-templates/.github/workflows/pr-title.yml@vX.Y.Z
```

The status check is named `<caller job> / <template job>`, here `pr-title / check`. Required checks in the consumer's ruleset use that name.

A template cannot have more permissions than the calling job grants.

## Versioning

- Releases are created automatically on merge to `main`, from pull request titles.
- One version covers the whole repository.
- A change that consumers use is titled `feat:` or `fix:`. Other types do not produce a release.
- A breaking change is marked with `!` in the title. While the version is 0.x it raises the minor version.
- Consumers upgrade by changing the pinned tag.

## Tag protection

Pinning by tag relies on published versions not moving:

- The `protect-release-tags` ruleset blocks moving and deleting `v*` tags, with no bypass.
- Immutable releases lock the tag of each release published since the setting was enabled.

This applies to this repository's templates only. Actions from outside the organisation are pinned by commit SHA.

## Changing a template

`self-ci.yml` calls templates by local path (`./.github/workflows/...`), so a pull request runs its own version of a template. A new gate is proven to fail on a throwaway pull request before consumers rely on it.

Deliberate violation.   
