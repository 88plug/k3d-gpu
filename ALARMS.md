# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-26T10:37:24Z. 15 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 16d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-25T19:18:20Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (16d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 18d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-25T19:18:25Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (18d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 9d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-25T19:18:31Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (9d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 9d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-25T19:18:35Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (9d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 16d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-25T19:18:39Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (16d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 16d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-25T19:18:43Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (16d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-26T06:45:42Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 7dca2839aec5: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 37f72a686fbdc7d2884df171665e3b2ca75178f5 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 7723406e23a2: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 8dfbf98af297: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at eeb8ce594638: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-26T10:36:43Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51905296542
Conclusion: **failure**, created 2026-12-26T05:50:28Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.7902933Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8050725Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8051118Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8088959Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8089259Z env:
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8092464Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:42.8092748Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:46.3375758Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:46.8994359Z #440 autobump/examples fc15e0d: ci.yml run 51834503041 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:47.4930758Z #441 autobump/flake 31ea9e8: ci.yml run 51837522690 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:48.1217517Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:48.7063240Z #446 autobump/packaging-images 800b2dc: ci.yml run 50949747676 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:49.3163599Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:49.8963450Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:50.5343390Z #450 autobump/vllm-recipes 333609c: ci.yml run 51840143742 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:51.0924202Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:51.7436309Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:52.3912837Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:52.9578093Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:53.5350134Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:54.0607110Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:54.6295860Z #458 autobump/convert-pins b200aca: ci.yml run 51742346399 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:55.2086658Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:55.8563436Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:56.4358270Z #461 autobump/devcontainer b8f39e1: ci.yml run 50413624832 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:57.0514546Z #462 autobump/gaudi-plugin b0dab3a: ci.yml run 51754108454 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:57.6784523Z #463 autobump/docs-build 57e2628: ci.yml run 51365117699 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:58.3316442Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:58.9119437Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4645125Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4696844Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4697286Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4735452Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4735688Z env:
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4738414Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-26T05:50:59.4738623Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:04.1789784Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:16.9863491Z #440 autobump/examples fc15e0d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:29.6360117Z #441 autobump/flake 31ea9e8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:30.2016393Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:43.0147547Z #446 autobump/packaging-images 800b2dc: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:55.6867389Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:51:56.2488181Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:09.0217608Z #450 autobump/vllm-recipes 333609c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:09.6291490Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:22.3228276Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:35.0272726Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:35.5761216Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:36.8146257Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:37.3785951Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:50.2609178Z #458 autobump/convert-pins b200aca: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:52:50.8936907Z #459 autobump/sglang 1c04039: canary.yml run 46566259531 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:03.6363602Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:16.6822126Z #461 autobump/devcontainer b8f39e1: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:17.2748184Z #462 autobump/gaudi-plugin b0dab3a: canary.yml run 51742703210 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:30.0158698Z #463 autobump/docs-build 57e2628: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:43.3392388Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:44.0470081Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:57.0006678Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T05:53:57.0041173Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51905296542 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-26T10:36:57Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51934785295
Conclusion: **failure**, created 2026-12-26T10:28:59Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-26T10:29:23.2713264Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2713608Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2747777Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2748018Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2748200Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2748403Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2748623Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.2748874Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:23.5216821Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: AMD EPYC 9V45 96-Core
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:24.3978048Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:24.9553434Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:29:45.1073209Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:30:25.2555248Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:30:25.2724299Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-26T10:30:25.2901590Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-26T10:36:19.3177999Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-26T10:36:19.3178342Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-26T10:36:19.3210495Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-26T10:36:19.3210799Z env:
Report Green only when every selected engine passed 2026-12-26T10:36:19.3211043Z   RC: 1
Report Green only when every selected engine passed 2026-12-26T10:36:19.3211287Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-26T10:36:19.4386339Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51934785295 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-26T10:37:18Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51907903123
Conclusion: **failure**, created 2026-12-26T06:15:24Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump dlstreamer, Bump cuda-test, Bump digests, Bump images, Bump k3s, Bump opt-in-manifests, Bump npu-umd, Bump llama-cpp, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3503219Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3503669Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3504410Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3504971Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3505214Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3505456Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3505676Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3505910Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3506140Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:48.3506347Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.2952926Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3138492Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3544300Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3580770Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3654753Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3782280Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3905661Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 61.4 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.3994022Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.5216534Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.5227999Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:51.9876873Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0111750Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0112109Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0112374Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0112858Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0113519Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0114204Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0114535Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0114803Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0115188Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0115513Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0115910Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0116579Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0117054Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0117579Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0117901Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0157608Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0157863Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0158055Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0158259Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0158474Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0158867Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0159298Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0159712Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0160425Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0160984Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0161242Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0161479Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0161698Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0161941Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0162157Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0164868Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0165160Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:52.0165493Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1030581Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1031555Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1032326Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1033057Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1034249Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-26T06:34:54.1206868Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51907903123 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-26T03:23:21Z, updated 2026-12-26T03:23:21Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/51838979077 at 2026-12-25T19:49:22Z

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

Opened 2026-12-26T10:37:24Z, updated 2026-12-26T10:37:24Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/51889900593 at 2026-12-26T03:23:07Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

