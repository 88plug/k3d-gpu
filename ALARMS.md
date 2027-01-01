# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2027-01-01T11:44:50Z. 14 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 22d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-31T20:24:13Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (22d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 24d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-31T20:24:18Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (24d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 15d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-31T20:24:22Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (15d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 22d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-31T20:24:27Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (22d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 22d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-31T20:24:32Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (22d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2027-01-01T10:16:43Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.56, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at b75f07e13118: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at b758c7e658f6: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2027-01-01T10:15:38Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/53111799155
Conclusion: **failure**, created 2027-01-01T08:15:29Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9250367Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9374771Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9375165Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9403872Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9404214Z env:
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9407070Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:40.9407369Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:44.2901438Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:44.9554551Z #440 autobump/examples b75f07e: ci.yml run 53032092313 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:45.6601934Z #441 autobump/flake 07243ab: ci.yml run 52927848865 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:46.2610731Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:46.9690463Z #446 autobump/packaging-images ef458c5: ci.yml run 53035424439 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:47.6691085Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:48.3531641Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:48.9741661Z #450 autobump/vllm-recipes d2937d6: ci.yml run 53109790253 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:49.6842480Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:50.2899210Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:50.9844003Z #454 autobump/gguf-convert-pip 08fc9e2: ci.yml run 52837217281 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:51.6972565Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:52.3915936Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:53.0810805Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:53.7773292Z #458 autobump/convert-pins b758c7e: ci.yml run 53107634484 at the head is in_progress/-; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:54.4153505Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:55.1032946Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:55.7892730Z #461 autobump/devcontainer 766511f: ci.yml run 52935364489 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:56.4215149Z #462 autobump/gaudi-plugin bfd356e: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:57.0173060Z #463 autobump/docs-build f5d1f6f: ci.yml run 52368529973 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:57.7454064Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:58.3297052Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0282421Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0844724Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0845228Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0875174Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0875674Z env:
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0878488Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2027-01-01T08:21:59.0878827Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:03.9721219Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:15.2246340Z #440 autobump/examples b75f07e: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:26.3217076Z #441 autobump/flake 07243ab: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:27.0027742Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:38.1767311Z #446 autobump/packaging-images ef458c5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:49.2685936Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:22:49.9555606Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:01.2760967Z #450 autobump/vllm-recipes d2937d6: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:02.0228929Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:13.2663239Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:24.5011514Z #454 autobump/gguf-convert-pip 08fc9e2: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:25.1292921Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:26.4263687Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:27.1364232Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:38.3306956Z #458 autobump/convert-pins b758c7e: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:38.8125664Z #459 autobump/sglang 1c04039: canary.yml run 52268766040 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:23:49.8495825Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:01.0506770Z #461 autobump/devcontainer 766511f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:01.6385292Z #462 autobump/gaudi-plugin bfd356e: canary.yml run 53107818017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:12.6235473Z #463 autobump/docs-build f5d1f6f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:24.0462920Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:24.5475905Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:35.4791549Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T08:24:35.4821349Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=53111799155 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2027-01-01T11:44:50Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/53133277609
Conclusion: **failure**, created 2027-01-01T11:39:57Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2027-01-01T11:40:13.5301493Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5301941Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5376071Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5376354Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5376556Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5376802Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5377071Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.5377382Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:13.8886910Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: AMD EPYC 7763 64-Core
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:14.7070247Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:15.3278738Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:40:35.6659031Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:41:16.1878598Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:41:16.2113404Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2027-01-01T11:41:16.2381241Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2027-01-01T11:44:12.6106919Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2027-01-01T11:44:12.6107181Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2027-01-01T11:44:12.6144795Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2027-01-01T11:44:12.6145007Z env:
Report Green only when every selected engine passed 2027-01-01T11:44:12.6145173Z   RC: 1
Report Green only when every selected engine passed 2027-01-01T11:44:12.6145345Z ##[endgroup]
Report Green only when every selected engine passed 2027-01-01T11:44:12.6208191Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=53133277609 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2027-01-01T10:16:09Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/53105711318
Conclusion: **failure**, created 2027-01-01T07:16:23Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump cuda-test, Bump dlstreamer, Bump digests, Bump images, Bump npu-umd, Bump opt-in-manifests, Bump k3s, Bump intel-plugins, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9543997Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9544248Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9544649Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9544962Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545105Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545246Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545379Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545519Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545659Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:41.9545788Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.6705081Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.6945775Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.7939102Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.7967350Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.8145484Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.8634731Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.9911462Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 4.3 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:43.9963736Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.1614513Z 
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.1622227Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.5623323Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6007752Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6008045Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6008283Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6008702Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6009257Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6009836Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6010115Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6010350Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6010672Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6010962Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6011290Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6011663Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6011914Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6012075Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6012254Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6049906Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050055Z env:
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050170Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050286Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050414Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050643Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6050888Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6051116Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6051504Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6051806Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6051953Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6052111Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6052248Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6052383Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6052513Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6054210Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6054379Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:44.6054571Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2606194Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2606863Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2607543Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2608235Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2609263Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2027-01-01T07:33:47.2750471Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=53105711318 -->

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

Opened 2027-01-01T10:16:16Z, updated 2027-01-01T10:16:16Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/53073935520 at 2027-01-01T02:10:17Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

