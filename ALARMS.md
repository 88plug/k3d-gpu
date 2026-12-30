# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-30T09:55:03Z. 15 open.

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

Opened 2026-11-22T21:49:57Z, updated 2026-12-30T08:03:01Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.56, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 3cf03fbd5da6: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs 404a3a3e461a61a380b1aea9655c4bf1012e4b01 (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at f8ebf5297521: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 318c6d5f0bb9ff5d6566593f538f7fdd35333f17 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at a82f2364e722: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at ac596dc1bc68: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 03689b430b99: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-30T09:54:31Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52706771002
Conclusion: **failure**, created 2026-12-30T07:53:26Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.2559430Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3926868Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3927291Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3953365Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3953802Z env:
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3956823Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:39.3957136Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:42.8512358Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:43.4085661Z #440 autobump/examples 3cf03fb: ci.yml run 52704675392 at the head is in_progress/-; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:43.9292350Z #441 autobump/flake f8ebf52: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:44.4790905Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:45.0216768Z #446 autobump/packaging-images bd8c420: ci.yml run 52618743047 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:45.6248392Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:46.1659408Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:46.6985163Z #450 autobump/vllm-recipes a82f236: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:47.3020315Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:47.8939566Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:48.4892848Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:49.0329849Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:49.6718493Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:50.2887582Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:50.8255910Z #458 autobump/convert-pins ac596dc: ci.yml run 52700980525 failure on attempt 1: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:51.4079826Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:52.0909236Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:52.5888197Z #461 autobump/devcontainer 0c5a617: ci.yml run 52607537784 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:53.1777469Z #462 autobump/gaudi-plugin 03689b4: only held ci.yml runs at the head: deferred, 1 bot ci.yml run(s) in flight (cap 1)
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:53.7435487Z #463 autobump/docs-build f5d1f6f: ci.yml run 52368529973 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:54.2802267Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:54.7956390Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3833095Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3887737Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3888237Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3914812Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3915178Z env:
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3917786Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:55.3918119Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-30T07:53:59.6577384Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:10.6962500Z #440 autobump/examples 3cf03fb: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:21.7098278Z #441 autobump/flake f8ebf52: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:22.2157783Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:33.1986395Z #446 autobump/packaging-images bd8c420: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:44.3000958Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:44.8575141Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:55.9820078Z #450 autobump/vllm-recipes a82f236: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:54:56.5868663Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:07.5549815Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:18.6655436Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:19.1907701Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:20.3315897Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:20.9735366Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:31.9676599Z #458 autobump/convert-pins ac596dc: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:32.6047334Z #459 autobump/sglang 1c04039: canary.yml run 52268766040 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:43.6750466Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:54.6694620Z #461 autobump/devcontainer 0c5a617: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:55:55.3567108Z #462 autobump/gaudi-plugin 03689b4: canary.yml run 52701372332 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:56:06.2958031Z #463 autobump/docs-build f5d1f6f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:56:17.5245996Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:56:18.0997260Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-30T07:56:29.0820502Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-30T07:56:29.0851072Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52706771002 -->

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

Opened 2026-11-30T09:02:10Z, updated 2026-12-30T09:54:58Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52698015484
Conclusion: **failure**, created 2026-12-30T06:51:12Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump dlstreamer, Bump images, Bump intel-plugins, Bump npu-umd, Bump llama-cpp, Bump k3s, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4582194Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4582617Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4583201Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4583642Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4583856Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4584065Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4584260Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4584475Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4584677Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:08.4584863Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.7067343Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.7347557Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.7716869Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.7786897Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.7889848Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.8077772Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.8229936Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 62.8 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.8297838Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.9471574Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:10.9480334Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4013313Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4204857Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4205149Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4205379Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4205769Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4206300Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4206870Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4207139Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4207369Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4207675Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4207939Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4208250Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4208759Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4209136Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4209382Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4209642Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4244131Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4244354Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4244529Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4244706Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4244898Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4245222Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4245570Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4245892Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4246451Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4246887Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4247110Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4247318Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4247511Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4247713Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4247905Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4250219Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4250471Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:11.4250749Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4692684Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4693614Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4695224Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4696117Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4697536Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-30T07:09:16.4858571Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52698015484 -->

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

Opened 2026-12-30T09:55:03Z, updated 2026-12-30T09:55:03Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/52661248327 at 2026-12-30T02:15:17Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

