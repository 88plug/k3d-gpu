# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-07T23:19:23Z. 9 open.

## `blind-spot:k3s`: k3s is 4d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-06T21:11:06Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (4d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 6d behind upstream with no open PR

Opened 2026-12-04T08:23:37Z, updated 2026-12-06T21:11:12Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (6d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-07T11:40:34Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 158.0.8127.107, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 2670697ae639: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.3.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at fcef077e9447: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-07T14:04:02Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47836633853
Conclusion: **failure**, created 2026-12-07T13:59:37Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-07T13:59:56.8087351Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8087769Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8124947Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8125242Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8125488Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8125730Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8125993Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:56.8126296Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:57.1637743Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: AMD EPYC 7763 64-Core
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:57.7740870Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T13:59:57.9599319Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T14:00:18.3873238Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T14:00:58.5422285Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T14:00:58.5655521Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-07T14:00:58.5881036Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-07T14:03:36.9802370Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-07T14:03:36.9802808Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-07T14:03:36.9836625Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-07T14:03:36.9837003Z env:
Report Green only when every selected engine passed 2026-12-07T14:03:36.9837264Z   RC: 1
Report Green only when every selected engine passed 2026-12-07T14:03:36.9837529Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-07T14:03:36.9906577Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47836633853 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-07T11:39:57Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47781897112
Conclusion: **failure**, created 2026-12-07T08:36:17Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump llama-cpp, Bump images, Bump k3s, Bump digests, Bump intel-plugins, Bump npu-umd, Bump opt-in-manifests, Bump ovms, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9527951Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9528399Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9529132Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9529697Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9529946Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9530182Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9607449Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9607755Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9608043Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:27.9608326Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.4410661Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.4625220Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.4986752Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.5023636Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.5093797Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.5198684Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.5286990Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 106.8 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.5367115Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.6567304Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:31.6576940Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1140317Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1373360Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1373697Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1373962Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1374447Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1375097Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1375798Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1376135Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1376411Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1376792Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1377119Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1377497Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1378140Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1378603Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1378881Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1379204Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1414615Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1414865Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1415051Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1415250Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1415453Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1415848Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1416274Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1416671Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1417393Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1417960Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1418350Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1418676Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1418896Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1419128Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1419351Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1422442Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1422737Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:57:32.1423073Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1675072Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1677312Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1679390Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1681514Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1682867Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu UNKNOWN STEP 2026-12-07T08:58:07.1846797Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47781897112 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-07T23:19:23Z, updated 2026-12-07T23:19:23Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47810901659 at 2026-12-07T11:31:12Z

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

