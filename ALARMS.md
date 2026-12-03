# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-03T03:00:20Z. 8 open.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-02T16:17:56Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-03T03:00:20Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47023583920
Conclusion: **failure**, created 2026-12-03T02:55:27Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-03T02:55:46.7086663Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7087129Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7125213Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7125778Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7125981Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7126232Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7126513Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:46.7126830Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:47.0729766Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: AMD EPYC 7763 64-Core
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:47.9792657Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:55:48.0567801Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:56:08.2029605Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:56:48.7125006Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:56:48.7366717Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-03T02:56:48.7614269Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-03T02:59:48.9297461Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-03T02:59:48.9297879Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-03T02:59:48.9330804Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-03T02:59:48.9331146Z env:
Report Green only when every selected engine passed 2026-12-03T02:59:48.9331424Z   RC: 1
Report Green only when every selected engine passed 2026-12-03T02:59:48.9331684Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-03T02:59:48.9395684Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47023583920 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-02T16:17:25Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/46799918883
Conclusion: **failure**, created 2026-12-02T03:05:09Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump ovms, Bump intel-plugins, Bump digests, Bump npu-umd, Bump vllm-xpu, Bump vllm-cpu, PR sglang
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4293173Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4293655Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4294268Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4294711Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4294959Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4295194Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4295424Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4295683Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4295915Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:01.4296137Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.5738684Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.6292118Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.7290603Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.7450103Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.7641252Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.8132640Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.8489442Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 30.4 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.8551278Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.9447804Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:04.9456318Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3427732Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3552119Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3552442Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3552701Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3553135Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3553633Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3554151Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3554452Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3554723Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3555069Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3555367Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3555815Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3556416Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3556802Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3557098Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3557408Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3589772Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3590092Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3590325Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3590544Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3590789Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3591164Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3591520Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3591887Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3592467Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3592923Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3593196Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3593434Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3593684Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3593920Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3594146Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3596346Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3596618Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:05.3596936Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.5903916Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.5905140Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.5906459Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.5908058Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.5909995Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu UNKNOWN STEP 2026-12-02T03:18:39.6077002Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=46799918883 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-03T03:00:05Z, updated 2026-12-03T03:00:05Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46922293040 at 2026-12-02T16:05:43Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

## `stale:canary.yml`: no successful scheduled run within 30 h

Opened 2026-12-01T02:03:59Z, updated 2026-12-01T02:03:59Z.

`canary.yml` (cron `29 3 * * *`, every 24 h) has no successful scheduled run within 30 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46261951991 at 2026-11-29T12:22:45Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

## `stale:freshness.yml`: no successful scheduled run within 12 h

Opened 2026-11-30T09:01:56Z, updated 2026-11-30T09:01:56Z.

`freshness.yml` (cron `23 */6 * * *`, every 6 h) has no successful scheduled run within 12 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46308004615 at 2026-11-29T20:42:19Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

## `stale:watchdog.yml`: no successful scheduled run within 7 h

Opened 2026-12-02T16:17:33Z, updated 2026-12-02T16:17:33Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46778644934 at 2026-12-02T00:24:42Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

