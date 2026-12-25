# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-25T11:02:21Z. 13 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 15d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-24T19:25:28Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (15d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 17d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-24T19:25:34Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (17d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 8d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-24T19:25:40Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (8d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 8d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-24T19:25:46Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (8d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 15d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-24T19:25:52Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (15d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 15d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-24T19:25:58Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (15d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-25T06:57:59Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 174510a9c711: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes e0c4a0522c35c4236e9f774b1ecc752ace501ac7 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at dc6960cc0730: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at b200acafb8ac: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at b0dab3abab79: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-25T11:01:54Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51774041854
Conclusion: **failure**, created 2026-12-25T10:57:20Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-25T10:57:40.7598751Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7599131Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7624943Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7625305Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7625563Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7625795Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7626116Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.7626407Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:40.9930061Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: Intel(R) Xeon(R) 6973
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:41.6257518Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:57:42.3276250Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:58:02.7916012Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:58:43.1079596Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:58:43.1245150Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-25T10:58:43.1451243Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-25T11:01:28.4960779Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-25T11:01:28.4961126Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-25T11:01:28.4994710Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-25T11:01:28.4995370Z env:
Report Green only when every selected engine passed 2026-12-25T11:01:28.4995617Z   RC: 1
Report Green only when every selected engine passed 2026-12-25T11:01:28.4995869Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-25T11:01:28.5057346Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51774041854 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-25T11:02:15Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51739799467
Conclusion: **failure**, created 2026-12-25T06:29:19Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump dlstreamer, Bump k3s, Bump intel-plugins, Bump npu-umd, Bump llama-cpp, Bump opt-in-manifests, Bump images, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6237738Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6238125Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6238683Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6239109Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6239340Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6239552Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6239754Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6239989Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6240215Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:36.6240574Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.5629634Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.6192673Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.6636615Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.6786395Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.6964446Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.7429615Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.7783278Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 29.3 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.7837119Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.8693501Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:38.8699968Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3525753Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3656517Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3657019Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3657288Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3657720Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3658201Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3658700Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3659004Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3659269Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3659602Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3659887Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3660223Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3661014Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3661392Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3661651Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3661911Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3685663Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3685993Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3686245Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3686466Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3686704Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3687066Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3687423Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3687754Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3688271Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3688758Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3689002Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3689266Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3689491Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3689712Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3689957Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3692179Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3692460Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:39.3692750Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5256954Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5258475Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5259035Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5259593Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5260785Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-25T06:46:42.5407147Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51739799467 -->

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

Opened 2026-12-25T11:02:21Z, updated 2026-12-25T11:02:21Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/51716531678 at 2026-12-25T03:23:30Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

