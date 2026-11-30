# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-11-30T09:02:37Z. 5 open.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-11-30T09:02:37Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs 9aa1957a97793db1ac0df0b9f6a9d1da286a24f9 (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at 0e73e32d1ca8: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 8778480e33dcbbbe5353eae8490004b7c1e698ac (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 39104836a9a2: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-11-30T09:02:10Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/46384109289
Conclusion: **failure**, created 2026-11-30T08:43:15Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump intel-plugins, Bump vllm-cpu, Bump vllm-xpu
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu Bump 2026-11-30T08:53:52.4771576Z   REASON: 
Bump vllm-cpu Bump 2026-11-30T08:53:52.4771825Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu Bump 2026-11-30T08:53:52.4772202Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu Bump 2026-11-30T08:53:52.4772610Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu Bump 2026-11-30T08:53:52.4772980Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu Bump 2026-11-30T08:53:52.4773564Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu Bump 2026-11-30T08:53:52.4774043Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu Bump 2026-11-30T08:53:52.4774474Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu Bump 2026-11-30T08:53:52.4774775Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu Bump 2026-11-30T08:53:52.4775171Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu Bump 2026-11-30T08:53:52.4775445Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu Bump 2026-11-30T08:53:52.4775695Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu Bump 2026-11-30T08:53:52.4777800Z   GH_TOKEN: ***
Bump vllm-cpu Bump 2026-11-30T08:53:52.4778123Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu Bump 2026-11-30T08:53:52.4778441Z ##[endgroup]
Bump vllm-cpu Bump 2026-11-30T08:54:27.1048321Z hack/bump: scripts/images-lock update --only: 409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu Bump 2026-11-30T08:54:27.1049102Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu Bump 2026-11-30T08:54:27.1049862Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu Bump 2026-11-30T08:54:27.1050643Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu Bump 2026-11-30T08:54:27.1051455Z images-lock: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1081)>
Bump vllm-cpu Bump 2026-11-30T08:54:27.1220718Z ##[error]Process completed with exit code 1.
Bump vllm-xpu Bump ﻿2026-11-30T08:54:37.2466622Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu Bump 2026-11-30T08:54:37.2466881Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2467036Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2467333Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2467723Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2468172Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2468352Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2468504Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2468715Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2468900Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2469131Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2469460Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2469763Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2470012Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2470278Z ^[[36;1mfi^[[0m
Bump vllm-xpu Bump 2026-11-30T08:54:37.2503693Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu Bump 2026-11-30T08:54:37.2503884Z env:
Bump vllm-xpu Bump 2026-11-30T08:54:37.2504009Z   GROUP: vllm-xpu
Bump vllm-xpu Bump 2026-11-30T08:54:37.2504170Z   REASON: 
Bump vllm-xpu Bump 2026-11-30T08:54:37.2504303Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu Bump 2026-11-30T08:54:37.2504553Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu Bump 2026-11-30T08:54:37.2504793Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu Bump 2026-11-30T08:54:37.2505017Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu Bump 2026-11-30T08:54:37.2505395Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu Bump 2026-11-30T08:54:37.2505722Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu Bump 2026-11-30T08:54:37.2505868Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu Bump 2026-11-30T08:54:37.2506018Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu Bump 2026-11-30T08:54:37.2506147Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu Bump 2026-11-30T08:54:37.2506283Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu Bump 2026-11-30T08:54:37.2506416Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu Bump 2026-11-30T08:54:37.2508111Z   GH_TOKEN: ***
Bump vllm-xpu Bump 2026-11-30T08:54:37.2508271Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu Bump 2026-11-30T08:54:37.2508463Z ##[endgroup]
Bump vllm-xpu Bump 2026-11-30T08:55:15.9610399Z hack/bump: scripts/images-lock update --only: 409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu Bump 2026-11-30T08:55:15.9611014Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu Bump 2026-11-30T08:55:15.9611843Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu Bump 2026-11-30T08:55:15.9612369Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu Bump 2026-11-30T08:55:15.9612904Z images-lock: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1081)>
Bump vllm-xpu Bump 2026-11-30T08:55:15.9752599Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=46384109289 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-11-30T09:01:48Z, updated 2026-11-30T09:01:48Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46337725454 at 2026-11-30T01:55:28Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

## `stale:freshness.yml`: no successful scheduled run within 12 h

Opened 2026-11-30T09:01:56Z, updated 2026-11-30T09:01:56Z.

`freshness.yml` (cron `23 */6 * * *`, every 6 h) has no successful scheduled run within 12 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46308004615 at 2026-11-29T20:42:19Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

