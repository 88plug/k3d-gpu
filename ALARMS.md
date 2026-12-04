# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-04T08:23:59Z. 9 open.

## `blind-spot:ovms`: ovms is 3d behind upstream with no open PR

Opened 2026-12-04T08:23:37Z, updated 2026-12-04T08:23:37Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (3d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-04T04:53:06Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): ci-chrome 158.0.8127.107, ci-helm4 v4.3.2, ci-shellcheck v0.12.0 and 3 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at f18398706919: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.3.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at cda801e405e1: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-04T04:52:15Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47268443847
Conclusion: **failure**, created 2026-12-04T04:41:43Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-04T04:42:01.4349897Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4350307Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4387578Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4387933Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4388127Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4388358Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4388618Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.4388917Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:01.7841002Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: AMD EPYC 7763 64-Core
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:02.6850357Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:02.7698380Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:42:22.8534393Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:43:03.2979806Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:43:03.3217546Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-04T04:43:03.3454330Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-04T04:51:39.3397476Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-04T04:51:39.3397882Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-04T04:51:39.3431830Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-04T04:51:39.3432227Z env:
Report Green only when every selected engine passed 2026-12-04T04:51:39.3432519Z   RC: 1
Report Green only when every selected engine passed 2026-12-04T04:51:39.3432816Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-04T04:51:39.3498001Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47268443847 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-03T18:15:51Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47061317962
Conclusion: **failure**, created 2026-12-03T07:50:51Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump images, Bump npu-umd, Bump intel-plugins, Bump vllm-xpu, Bump ovms, Bump vllm-cpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2275279Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2275927Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2276691Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2277366Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2277703Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2278038Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2278370Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2278703Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2279094Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:48.2279410Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.0136909Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.0569356Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.0892956Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.0993832Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.1130884Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.1412479Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.1641644Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 41.7 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.1725831Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.2898873Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.2909145Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.7920481Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8089437Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8089862Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8090240Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8090830Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8091565Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8092251Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8092654Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8093055Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8093958Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8094361Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8094861Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8095606Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8096198Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8096600Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8097014Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8120173Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8120565Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8120864Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8121193Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8121508Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8121974Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8122552Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8123030Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8123960Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8124570Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8124931Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8125321Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8125639Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8125971Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8126298Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8129260Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8129680Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:03:51.8130202Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.8972790Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.8974259Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.8975160Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.8976210Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.8977029Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu UNKNOWN STEP 2026-12-03T08:04:33.9154219Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47061317962 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-04T04:52:01Z, updated 2026-12-04T04:52:01Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47170461355 at 2026-12-03T18:08:51Z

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

Opened 2026-12-03T08:16:04Z, updated 2026-12-04T04:52:41Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47210988992 at 2026-12-03T21:50:38Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

