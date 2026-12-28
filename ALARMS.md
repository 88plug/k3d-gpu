# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-28T12:14:08Z. 14 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 18d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-27T22:55:21Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (18d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 20d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-27T14:07:08Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (20d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 11d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-27T22:55:26Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (11d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 11d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-27T14:07:13Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (11d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 18d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-27T22:55:31Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (18d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 18d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-27T22:55:35Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (18d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-28T08:15:38Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.56, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 6db0aea2324d: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 6622e00740b7fd1e49d98e955c7af8330b40e141 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 9ee1a7ff6453: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at dbadf688a305: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/461 chore(devcontainer): dev-shellcheck 0.12.0, dev-hadolint 2.18.0, dev-helm 4.3.3 (`autobump/devcontainer`, open since 2026-12-03T08:07:06Z): ci.yml at 1dc9ad1b43b9: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 973d08dc717d: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-28T12:14:08Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52253235536
Conclusion: **failure**, created 2026-12-28T08:04:40Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6207813Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6345013Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6345270Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6384780Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6384994Z env:
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6387200Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-28T08:05:59.6387393Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:02.5458187Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:03.2108990Z #440 autobump/examples 6db0aea: ci.yml run 52249811738 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:03.7855210Z #441 autobump/flake 31ea9e8: ci.yml run 51837522690 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:04.3168587Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:04.8921621Z #446 autobump/packaging-images 800b2dc: ci.yml run 50949747676 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:05.3946305Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:05.9190566Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:11.9514256Z #450 autobump/vllm-recipes 9ee1a7f: only held ci.yml runs at the head; dispatched ci.yml (run 52253454925)
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:12.5207356Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:13.1275019Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:13.7177997Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:14.2229887Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:14.8483806Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:15.3897588Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:15.9212792Z #458 autobump/convert-pins dbadf68: ci.yml run 52246557721 failure on attempt 1: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:16.5843431Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:17.0848009Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:17.5953622Z #461 autobump/devcontainer 1dc9ad1: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:18.1903416Z #462 autobump/gaudi-plugin 973d08d: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:18.8069379Z #463 autobump/docs-build 57e2628: ci.yml run 51365117699 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:19.3760702Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:19.9828205Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6164217Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6207267Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6207631Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6240514Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6240722Z env:
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6242955Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:20.6243151Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:25.2204953Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:35.3411599Z #440 autobump/examples 6db0aea: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:45.2431452Z #441 autobump/flake 31ea9e8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:45.8507728Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:06:55.7172664Z #446 autobump/packaging-images 800b2dc: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:05.8220749Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:06.4101915Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:16.7423841Z #450 autobump/vllm-recipes 9ee1a7f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:17.4191769Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:27.4949452Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:37.6367705Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:38.2933972Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:39.4802068Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:40.0180362Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:49.9961276Z #458 autobump/convert-pins dbadf68: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:07:50.4911445Z #459 autobump/sglang 1c04039: canary.yml run 52122868015 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:00.3880361Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:10.4034944Z #461 autobump/devcontainer 1dc9ad1: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:11.1637372Z #462 autobump/gaudi-plugin 973d08d: canary.yml run 52246828931 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:21.5332449Z #463 autobump/docs-build 57e2628: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:32.0245330Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:32.5705265Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:42.5434067Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T08:08:42.5461975Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52253235536 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-27T14:00:23Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52096026453
Conclusion: **failure**, created 2026-12-27T10:37:42Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (llama-sycl), Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-27T10:47:07.1580286Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-27T10:47:07.1580652Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-27T10:47:07.1617034Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-27T10:47:07.1617315Z env:
Report UNKNOWN STEP 2026-12-27T10:47:07.1622447Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-27T10:47:07.1628087Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-27T10:47:07.1628317Z   REF: main
Report UNKNOWN STEP 2026-12-27T10:47:07.1628488Z ##[endgroup]
Report UNKNOWN STEP 2026-12-27T10:47:07.2371349Z ## Canary red: gaudi-vllm, llama-sycl
Report UNKNOWN STEP 2026-12-27T10:47:07.2371631Z 
Report UNKNOWN STEP 2026-12-27T10:47:07.2371822Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-27T10:47:07.2372181Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-27T10:47:07.2373316Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-27T10:47:07.2375164Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2376357Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2377742Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-27T10:47:07.2378797Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 49s, cluster created in 8s, ready in 70s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-27T10:47:07.2379894Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-27T10:47:07.2381334Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-27T10:47:07.2382976Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-27T10:47:07.2384928Z | llama-sycl | surface | fail | False | False | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "ghcr.io/ggml-org/llama.cpp@sha256:738f507eef7069c31fcd643852a8e1a
Report UNKNOWN STEP 2026-12-27T10:47:07.2386159Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2386797Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2387497Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-27T10:47:07.2388276Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-27T10:47:07.2388959Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2389542Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-27T10:47:07.2389845Z 
Report UNKNOWN STEP 2026-12-27T10:47:07.2390207Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-27T10:47:07.2390507Z 
Report UNKNOWN STEP 2026-12-27T10:47:07.2555054Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-27T10:47:07.2555362Z with:
Report UNKNOWN STEP 2026-12-27T10:47:07.2555536Z   name: canary-result
Report UNKNOWN STEP 2026-12-27T10:47:07.2555733Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-27T10:47:07.2555940Z   retention-days: 30
Report UNKNOWN STEP 2026-12-27T10:47:07.2556134Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-27T10:47:07.2556333Z   compression-level: 6
Report UNKNOWN STEP 2026-12-27T10:47:07.2556518Z   overwrite: false
Report UNKNOWN STEP 2026-12-27T10:47:07.2556704Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-27T10:47:07.2556934Z   archive: true
Report UNKNOWN STEP 2026-12-27T10:47:07.2557116Z ##[endgroup]
Report UNKNOWN STEP 2026-12-27T10:47:07.3662840Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-27T10:47:07.3673212Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-27T10:47:07.3689264Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-27T10:47:07.6129356Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-27T10:47:07.6153564Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-27T10:47:07.7831336Z Uploaded bytes 2304
Report UNKNOWN STEP 2026-12-27T10:47:07.8263164Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-27T10:47:07.8264069Z SHA256 digest of uploaded artifact is ef45770f215afc4b97317af938c753e05909f9317e61fd3562f1561aeb4e2c55
Report UNKNOWN STEP 2026-12-27T10:47:07.8264730Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-27T10:47:08.2512376Z Artifact canary-result successfully finalized. Artifact ID 17970343933
Report UNKNOWN STEP 2026-12-27T10:47:08.2513265Z Artifact canary-result has been successfully uploaded! Final size is 2304 bytes. Artifact ID is 17970343933
Report UNKNOWN STEP 2026-12-27T10:47:08.2515923Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/52096026453/artifacts/17970343933
Report UNKNOWN STEP 2026-12-27T10:47:08.3546024Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-27T10:47:08.3546274Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-27T10:47:08.3577561Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-27T10:47:08.3577765Z env:
Report UNKNOWN STEP 2026-12-27T10:47:08.3577929Z   RC: 1
Report UNKNOWN STEP 2026-12-27T10:47:08.3578090Z ##[endgroup]
Report UNKNOWN STEP 2026-12-27T10:47:08.4763072Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52096026453 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-28T07:26:09Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52243803895
Conclusion: **failure**, created 2026-12-28T06:58:25Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump flake, Bump dlstreamer, Bump images, Bump llama-cpp, Bump npu-umd, Bump k3s, Bump intel-plugins, Bump opt-in-manifests, Bump vllm-xpu, Bump vllm-cpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu Bump 2026-12-28T07:16:29.2671487Z   REASON: 
Bump vllm-xpu Bump 2026-12-28T07:16:29.2671736Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu Bump 2026-12-28T07:16:29.2672154Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu Bump 2026-12-28T07:16:29.2672525Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu Bump 2026-12-28T07:16:29.2672885Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu Bump 2026-12-28T07:16:29.2673426Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu Bump 2026-12-28T07:16:29.2673881Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu Bump 2026-12-28T07:16:29.2674141Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu Bump 2026-12-28T07:16:29.2674390Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu Bump 2026-12-28T07:16:29.2674671Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu Bump 2026-12-28T07:16:29.2674916Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu Bump 2026-12-28T07:16:29.2675172Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu Bump 2026-12-28T07:16:29.2677566Z   GH_TOKEN: ***
Bump vllm-xpu Bump 2026-12-28T07:16:29.2677842Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu Bump 2026-12-28T07:16:29.2678175Z ##[endgroup]
Bump vllm-xpu Bump 2026-12-28T07:16:33.9832542Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu Bump 2026-12-28T07:16:33.9833384Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu Bump 2026-12-28T07:16:33.9834111Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu Bump 2026-12-28T07:16:33.9834668Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu Bump 2026-12-28T07:16:33.9835466Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu Bump 2026-12-28T07:16:33.9996524Z ##[error]Process completed with exit code 1.
Bump vllm-cpu Bump ﻿2026-12-28T07:15:59.7716240Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu Bump 2026-12-28T07:15:59.7716531Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7717019Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7717418Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7717945Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7718499Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7718760Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7718989Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7719299Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7719567Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7719878Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7720349Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7720740Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7720972Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7721230Z ^[[36;1mfi^[[0m
Bump vllm-cpu Bump 2026-12-28T07:15:59.7755263Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu Bump 2026-12-28T07:15:59.7755487Z env:
Bump vllm-cpu Bump 2026-12-28T07:15:59.7755659Z   GROUP: vllm-cpu
Bump vllm-cpu Bump 2026-12-28T07:15:59.7755834Z   REASON: 
Bump vllm-cpu Bump 2026-12-28T07:15:59.7756017Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu Bump 2026-12-28T07:15:59.7756345Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu Bump 2026-12-28T07:15:59.7756874Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu Bump 2026-12-28T07:15:59.7757207Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu Bump 2026-12-28T07:15:59.7757772Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu Bump 2026-12-28T07:15:59.7758204Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu Bump 2026-12-28T07:15:59.7758413Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu Bump 2026-12-28T07:15:59.7758624Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu Bump 2026-12-28T07:15:59.7758812Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu Bump 2026-12-28T07:15:59.7759010Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu Bump 2026-12-28T07:15:59.7759198Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu Bump 2026-12-28T07:15:59.7761808Z   GH_TOKEN: ***
Bump vllm-cpu Bump 2026-12-28T07:15:59.7762068Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu Bump 2026-12-28T07:15:59.7762354Z ##[endgroup]
Bump vllm-cpu Bump 2026-12-28T07:16:07.0362458Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-cpu Bump 2026-12-28T07:16:07.0363426Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-cpu Bump 2026-12-28T07:16:07.0364321Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-cpu Bump 2026-12-28T07:16:07.0365169Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-cpu Bump 2026-12-28T07:16:07.0366037Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-cpu Bump 2026-12-28T07:16:07.0519342Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52243803895 -->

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

