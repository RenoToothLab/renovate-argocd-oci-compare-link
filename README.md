# Wrong compare link for host-qualified package names

Minimal reproduction for Renovate: the "Compare Source" link ignores chart-prefixed tags when the package name includes a registry host.

## Verification results

All pull requests were created by self-hosted Renovate runs on this repository, each starting with an empty cache.

| Renovate version | Pull request | Compare links |
| --- | --- | --- |
| `main` at [`6b01abe61d`](https://github.com/renovatebot/renovate/commit/6b01abe61d) | [#1](https://github.com/RenoToothLab/renovate-argocd-oci-compare-link/pull/1) | Wrong: `v0.9.1...v0.9.2`, `v0.9.2...v0.9.3` |
| The same commit with the first commit of [renovatebot/renovate#49373](https://github.com/renovatebot/renovate/pull/49373) | [#2](https://github.com/RenoToothLab/renovate-argocd-oci-compare-link/pull/2) | Correct: `gha-runner-scale-set-0.9.1...gha-runner-scale-set-0.9.2`, `gha-runner-scale-set-0.9.2...gha-runner-scale-set-0.9.3` |
| The same pull request at [`97c3ba0b3c`](https://github.com/renovatebot/renovate/commit/97c3ba0b3c) (both commits) | [#3](https://github.com/RenoToothLab/renovate-argocd-oci-compare-link/pull/3) | Correct: `gha-runner-scale-set-0.9.1...gha-runner-scale-set-0.9.2`, `gha-runner-scale-set-0.9.2...gha-runner-scale-set-0.9.3` |

The second commit fixes two cases that need other tags than this source repository has, so those are covered by unit tests only.

The same setup on the hosted app: [RenoTooth/renovate-argocd-oci-compare-link](https://github.com/RenoTooth/renovate-argocd-oci-compare-link).

## Setup

[`application.yaml`](application.yaml) is an Argo CD `Application` that uses an OCI Helm chart.
The `argocd` manager names this dependency by its full registry path: `ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set`.

The source repository, [`actions/actions-runner-controller`](https://github.com/actions/actions-runner-controller), has two sets of tags with the same version numbers:

- `gha-runner-scale-set-0.9.x` for this chart
- `v0.9.x` for an older, unrelated release line

## Current behavior

In the update PR from `0.9.1` to `0.9.3`, the release notes come from the correct `gha-runner-scale-set-0.9.x` releases, but the "Compare Source" links use the unrelated tags:

- <https://github.com/actions/actions-runner-controller/compare/v0.9.1...v0.9.2>
- <https://github.com/actions/actions-runner-controller/compare/v0.9.2...v0.9.3>

## Expected behavior

The "Compare Source" links use the chart's own tags, like the release notes do:

- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.1...gha-runner-scale-set-0.9.2>
- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.2...gha-runner-scale-set-0.9.3>

## Cause

[renovatebot/renovate#45176](https://github.com/renovatebot/renovate/pull/45176) made release notes matching strip the registry host from the package name.
The tag lookup for compare links (`findTagOfRelease`) still matches the full name only.
