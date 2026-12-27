# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-27T00:07:02Z. 14 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 17d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-26T22:33:00Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (17d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 19d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-26T13:56:39Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (19d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 10d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-26T22:33:07Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (10d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 10d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-26T13:56:48Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (10d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 17d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-26T22:33:14Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (17d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 17d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-26T22:33:19Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (17d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-26T22:34:34Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.55, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 38b56936a54e: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 03585da390ee7c6610abfe189fe4601d7f5d1e8e (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 78f6dc213c19: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 8dfbf98af297: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-27T00:06:38Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52013439542
Conclusion: **failure**, created 2026-12-26T21:47:18Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0637650Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0847076Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0847378Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0883006Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0883224Z env:
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0885509Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:31.0885702Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:34.5990159Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:35.2913286Z #440 autobump/examples 31d7f7b: ci.yml run 51956929362 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:36.0922874Z #441 autobump/flake 31ea9e8: ci.yml run 51837522690 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:36.8521118Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:37.5261508Z #446 autobump/packaging-images 800b2dc: ci.yml run 50949747676 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:38.2921080Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:39.0944558Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:39.8397569Z #450 autobump/vllm-recipes 8782154: ci.yml run 51960043616 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:40.5307242Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:41.2257875Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:42.0048841Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:42.7032442Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:43.4005864Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:44.2056023Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:44.8903117Z #458 autobump/convert-pins 8dfbf98: ci.yml run 51910154885 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:45.6748119Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:46.3484645Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:47.0917259Z #461 autobump/devcontainer b8f39e1: ci.yml run 50413624832 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:47.8527760Z #462 autobump/gaudi-plugin eeb8ce5: ci.yml run 51920121788 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:48.6235238Z #463 autobump/docs-build 57e2628: ci.yml run 51365117699 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:49.3715561Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.0724637Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7824141Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7865370Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7865742Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7898583Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7898806Z env:
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7901078Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:50.7901273Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-26T21:47:55.9894625Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:06.6369786Z #440 autobump/examples 31d7f7b: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:17.0152570Z #441 autobump/flake 31ea9e8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:17.7650011Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:28.1145343Z #446 autobump/packaging-images 800b2dc: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:38.5777180Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:39.3281935Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:49.7195459Z #450 autobump/vllm-recipes 8782154: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:48:50.4164959Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:00.6844920Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:11.2790200Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:12.0109919Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:13.6468223Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:14.3616196Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:24.7201194Z #458 autobump/convert-pins 8dfbf98: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:25.4939691Z #459 autobump/sglang 1c04039: canary.yml run 46566259531 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:35.7604745Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:45.9985241Z #461 autobump/devcontainer b8f39e1: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:46.6681209Z #462 autobump/gaudi-plugin eeb8ce5: canary.yml run 51910428516 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:49:57.0556912Z #463 autobump/docs-build 57e2628: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:50:08.0950273Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:50:08.7996330Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-26T21:50:19.2672146Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-26T21:50:19.2702260Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52013439542 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-26T13:07:05Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51934785295
Conclusion: **failure**, created 2026-12-26T10:28:59Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-26T10:36:18.2370652Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-26T10:36:18.2371158Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-26T10:36:18.2409141Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-26T10:36:18.2409462Z env:
Report UNKNOWN STEP 2026-12-26T10:36:18.2416912Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-26T10:36:18.2424730Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-26T10:36:18.2425063Z   REF: main
Report UNKNOWN STEP 2026-12-26T10:36:18.2425301Z ##[endgroup]
Report UNKNOWN STEP 2026-12-26T10:36:18.2946408Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-26T10:36:18.2946701Z 
Report UNKNOWN STEP 2026-12-26T10:36:18.2946995Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-26T10:36:18.2947397Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-26T10:36:18.2948742Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-26T10:36:18.2950434Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.1s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2951521Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2953095Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-26T10:36:18.2954547Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 40s, cluster created in 8s, ready in 69s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-26T10:36:18.2956012Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-26T10:36:18.2957973Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-26T10:36:18.2960273Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-26T10:36:18.2961870Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2962844Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2963614Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2964496Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-26T10:36:18.2965468Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-26T10:36:18.2966289Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2966986Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-26T10:36:18.2967374Z 
Report UNKNOWN STEP 2026-12-26T10:36:18.2967680Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-26T10:36:18.2968055Z 
Report UNKNOWN STEP 2026-12-26T10:36:18.3104511Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-26T10:36:18.3104938Z with:
Report UNKNOWN STEP 2026-12-26T10:36:18.3105195Z   name: canary-result
Report UNKNOWN STEP 2026-12-26T10:36:18.3105480Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-26T10:36:18.3105769Z   retention-days: 30
Report UNKNOWN STEP 2026-12-26T10:36:18.3106043Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-26T10:36:18.3106327Z   compression-level: 6
Report UNKNOWN STEP 2026-12-26T10:36:18.3106602Z   overwrite: false
Report UNKNOWN STEP 2026-12-26T10:36:18.3106878Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-26T10:36:18.3107171Z   archive: true
Report UNKNOWN STEP 2026-12-26T10:36:18.3107422Z ##[endgroup]
Report UNKNOWN STEP 2026-12-26T10:36:18.4280332Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-26T10:36:18.4284122Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-26T10:36:18.4284735Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-26T10:36:18.6742234Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-26T10:36:18.6786392Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-26T10:36:18.8344317Z Uploaded bytes 2277
Report UNKNOWN STEP 2026-12-26T10:36:18.8741906Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-26T10:36:18.8742701Z SHA256 digest of uploaded artifact is 0d911feb3372140ff848842a7d44f244122a2422022230aa62b258cbdf56e21b
Report UNKNOWN STEP 2026-12-26T10:36:18.8743430Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-26T10:36:19.2945796Z Artifact canary-result successfully finalized. Artifact ID 17907395960
Report UNKNOWN STEP 2026-12-26T10:36:19.2946702Z Artifact canary-result has been successfully uploaded! Final size is 2277 bytes. Artifact ID is 17907395960
Report UNKNOWN STEP 2026-12-26T10:36:19.2948979Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/51934785295/artifacts/17907395960
Report UNKNOWN STEP 2026-12-26T10:36:19.3178011Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-26T10:36:19.3178344Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-26T10:36:19.3210501Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-26T10:36:19.3210801Z env:
Report UNKNOWN STEP 2026-12-26T10:36:19.3211045Z   RC: 1
Report UNKNOWN STEP 2026-12-26T10:36:19.3211298Z ##[endgroup]
Report UNKNOWN STEP 2026-12-26T10:36:19.4386362Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51934785295 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-27T00:07:02Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52015395562
Conclusion: **failure**, created 2026-12-26T22:04:27Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump dlstreamer, Bump cuda-test, Bump images, Bump llama-cpp, Bump k3s, Bump opt-in-manifests, Bump npu-umd, Bump intel-plugins, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3706833Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3781575Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3783584Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3785301Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3786034Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3786742Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3787437Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3788206Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3788938Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:35.3789653Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:38.8880325Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:38.9202181Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:38.9677145Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:38.9752295Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:38.9861027Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.0062562Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.0220891Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 62.9 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.0304938Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.1492714Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.1503983Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6631203Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6861883Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6862254Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6862525Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6863102Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6863795Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6864740Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6865330Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6865617Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6866008Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6866343Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6866740Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6867403Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6867890Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6868182Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6868499Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6908227Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6908514Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6908714Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6908957Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6909184Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6909623Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6910072Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6910503Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6911241Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6911812Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6912074Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6912325Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6912555Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6912804Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6913044Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6915865Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6916198Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:39.6916547Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0538669Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0539856Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0541250Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0542707Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0544747Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-26T22:22:42.0706475Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52015395562 -->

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

