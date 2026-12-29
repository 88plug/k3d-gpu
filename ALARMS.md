# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-29T21:35:57Z. 15 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 20d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-29T20:37:58Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (20d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 22d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-29T20:38:03Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (22d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 13d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-29T20:38:08Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (13d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 13d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-29T20:38:13Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (13d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 20d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-29T20:38:18Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (20d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 20d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-29T20:38:23Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (20d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-29T20:39:47Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.56, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 6fd6ceea5844: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/446 chore(packaging-images): image:packaging-images:goreleaser/nfpm:v2.49.0 v2.49.2, image:packaging-images:debian:trixie-slim trixie-slim, image:packaging-images:ghcr.io/homebrew/brew:7.0.13 7.0.24 and 1 more (`autobump/packaging-images`, open since 2026-11-19T21:16:13Z): ci.yml at bd8c420dc120: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes edcb71211852daf3eb8d625b1461e3ad89bd1eca (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at d59ecbaf3bf3: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 950f064664d9: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/461 chore(devcontainer): dev-shellcheck 0.12.0, dev-hadolint 2.19.0, dev-helm 4.3.3 (`autobump/devcontainer`, open since 2026-12-03T08:07:06Z): ci.yml at 0c5a617493d6: pull_request action_required, workflow_dispatch in_progress

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-29T20:38:53Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52589675117
Conclusion: **failure**, created 2026-12-29T18:49:18Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5073643Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5220497Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5220845Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5245777Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5246152Z env:
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5248472Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:30.5248750Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:33.5970210Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:34.2451107Z #440 autobump/examples 68efcda: ci.yml run 52478451096 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:34.8937182Z #441 autobump/flake 8e074a8: ci.yml run 52304083276 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:35.4736030Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:36.0986901Z #446 autobump/packaging-images dc467c8: ci.yml run 52376513719 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:36.7631578Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:37.4835900Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:38.0984849Z #450 autobump/vllm-recipes e1de5d2: ci.yml run 52482222958 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:38.6666122Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:39.2639396Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:39.8561907Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:40.4845555Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:41.1866773Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:41.7845178Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:42.4131696Z #458 autobump/convert-pins 950f064: ci.yml run 52475510035 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:42.9930923Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:43.6175008Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:44.2777044Z #461 autobump/devcontainer 1dc9ad1: ci.yml run 52259115204 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:44.8694565Z #462 autobump/gaudi-plugin 0fb1f42: ci.yml run 52487285564 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:45.4950148Z #463 autobump/docs-build f5d1f6f: ci.yml run 52368529973 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:46.0779955Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:46.6336482Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2762718Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2810588Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2811052Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2832862Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2833176Z env:
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2835527Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:47.2835783Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-29T18:49:52.3937141Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:02.0189894Z #440 autobump/examples 68efcda: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:11.2899595Z #441 autobump/flake 8e074a8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:11.7333503Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:21.1309922Z #446 autobump/packaging-images dc467c8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:30.7368357Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:31.1903795Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:40.6340955Z #450 autobump/vllm-recipes e1de5d2: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:41.3578083Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-29T18:50:50.7493778Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:00.3146928Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:00.9391768Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:02.2253661Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:02.8018040Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:12.3397673Z #458 autobump/convert-pins 950f064: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:12.9997609Z #459 autobump/sglang 1c04039: canary.yml run 52268766040 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:22.5118731Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:32.0718039Z #461 autobump/devcontainer 1dc9ad1: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:32.6581168Z #462 autobump/gaudi-plugin 0fb1f42: canary.yml run 52475812470 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:42.1629933Z #463 autobump/docs-build f5d1f6f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:52.0557267Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:51:52.5355924Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-29T18:52:01.9647403Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-29T18:52:01.9676090Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52589675117 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-29T13:59:54Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52510949887
Conclusion: **failure**, created 2026-12-29T11:28:49Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-29T12:14:27.5664158Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-29T12:14:27.5665250Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-29T12:14:27.5720091Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-29T12:14:27.5720568Z env:
Report UNKNOWN STEP 2026-12-29T12:14:27.5736260Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-29T12:14:27.5749978Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-29T12:14:27.5750626Z   REF: main
Report UNKNOWN STEP 2026-12-29T12:14:27.5751068Z ##[endgroup]
Report UNKNOWN STEP 2026-12-29T12:14:27.8756369Z ## Canary red: node, gaudi-vllm
Report UNKNOWN STEP 2026-12-29T12:14:27.8756908Z 
Report UNKNOWN STEP 2026-12-29T12:14:27.8757208Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-29T12:14:27.8757840Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-29T12:14:27.8760069Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-29T12:14:27.8763077Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.1s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8764992Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8767818Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-29T12:14:27.8769816Z | node | node | fail | False | False | `rancher/k3s:v1.37.2-k3s1` | no result: the job failed or was cancelled before writing one |
Report UNKNOWN STEP 2026-12-29T12:14:27.8771636Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-29T12:14:27.8774154Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-29T12:14:27.8777045Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-29T12:14:27.8779179Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8780208Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8781640Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8783574Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-29T12:14:27.8785043Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-29T12:14:27.8786109Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8787262Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-29T12:14:27.8787757Z 
Report UNKNOWN STEP 2026-12-29T12:14:27.8788144Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-29T12:14:27.8788626Z 
Report UNKNOWN STEP 2026-12-29T12:14:27.9611743Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-29T12:14:27.9612641Z with:
Report UNKNOWN STEP 2026-12-29T12:14:27.9613098Z   name: canary-result
Report UNKNOWN STEP 2026-12-29T12:14:27.9613627Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-29T12:14:27.9614172Z   retention-days: 30
Report UNKNOWN STEP 2026-12-29T12:14:27.9614680Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-29T12:14:27.9615214Z   compression-level: 6
Report UNKNOWN STEP 2026-12-29T12:14:27.9615720Z   overwrite: false
Report UNKNOWN STEP 2026-12-29T12:14:27.9616226Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-29T12:14:27.9616772Z   archive: true
Report UNKNOWN STEP 2026-12-29T12:14:27.9617251Z ##[endgroup]
Report UNKNOWN STEP 2026-12-29T12:14:28.1086583Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-29T12:14:28.1122374Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-29T12:14:28.1123312Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-29T12:14:28.3273364Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-29T12:14:28.3330076Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-29T12:14:28.3969475Z Uploaded bytes 2251
Report UNKNOWN STEP 2026-12-29T12:14:28.4105747Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-29T12:14:28.4107253Z SHA256 digest of uploaded artifact is 1c22b0e9bbba12f2a1e1e9cdb0613ff9263bddf3f4268c67f70fef665a146a5a
Report UNKNOWN STEP 2026-12-29T12:14:28.4108588Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-29T12:14:28.7565828Z Artifact canary-result successfully finalized. Artifact ID 18143581248
Report UNKNOWN STEP 2026-12-29T12:14:28.7567388Z Artifact canary-result has been successfully uploaded! Final size is 2251 bytes. Artifact ID is 18143581248
Report UNKNOWN STEP 2026-12-29T12:14:28.7570100Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/52510949887/artifacts/18143581248
Report UNKNOWN STEP 2026-12-29T12:14:28.7694432Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-29T12:14:28.7694827Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-29T12:14:28.7733607Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-29T12:14:28.7733949Z env:
Report UNKNOWN STEP 2026-12-29T12:14:28.7734205Z   RC: 1
Report UNKNOWN STEP 2026-12-29T12:14:28.7734461Z ##[endgroup]
Report UNKNOWN STEP 2026-12-29T12:14:28.7801963Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52510949887 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-29T21:35:52Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52604024489
Conclusion: **failure**, created 2026-12-29T20:10:39Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump dlstreamer, Bump cuda-test, Bump npu-umd, Bump k3s, Bump intel-plugins, Bump llama-cpp, Bump images, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1744635Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1745095Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1745843Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1746422Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1746695Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1746955Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1747198Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1747470Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1747716Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:13.1747942Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.8411057Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.8652306Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.8997824Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.9032332Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.9099869Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.9205335Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.9282077Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 110.6 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:15.9365813Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.0593340Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.0603236Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.5782256Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6020599Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6020959Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6021244Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6022075Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6022748Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6023460Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6023810Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6024090Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6024479Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6024816Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6025211Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6025851Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6026317Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6026613Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6026931Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6068538Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6068817Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6069037Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6069262Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6069496Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6069913Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6070356Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6070766Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6071697Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6072280Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6072562Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6072846Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6073090Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6073345Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6073591Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6076672Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6076994Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:16.6077343Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6488238Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6489409Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6490524Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6491266Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6492723Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-29T20:29:19.6668512Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52604024489 -->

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

Opened 2026-12-29T21:35:57Z, updated 2026-12-29T21:35:57Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/52536142969 at 2026-12-29T13:59:20Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

