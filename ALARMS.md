# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-28T23:00:40Z. 15 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 19d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-28T19:33:24Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (19d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 21d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-28T19:33:29Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (21d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 12d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-28T19:33:34Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (12d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 12d behind upstream with no open PR

Opened 2026-12-23T14:31:07Z, updated 2026-12-28T13:01:27Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.2.0 was published 2026-12-16T10:52:54Z (12d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 19d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-28T19:33:41Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (19d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 19d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-28T19:33:48Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (19d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-28T19:07:25Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.56, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at ea48ab2dfbff: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.16.0 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at 118230ec48f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at dbadf688a305: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:bot-sweep.yml`: scheduled run failure

Opened 2026-12-26T00:06:47Z, updated 2026-12-28T23:00:08Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52363621388
Conclusion: **failure**, created 2026-12-28T18:59:16Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5787974Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5963335Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5963877Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5995117Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5995397Z env:
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5997589Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:27.5998194Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:30.6075590Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:31.2554459Z #440 autobump/examples ea48ab2: ci.yml run 52299321846 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:31.7959520Z #441 autobump/flake 8e074a8: ci.yml run 52304083276 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:32.4228043Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:33.0287359Z #446 autobump/packaging-images 800b2dc: ci.yml run 50949747676 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:33.6993658Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:34.3764460Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:35.0684166Z #450 autobump/vllm-recipes 23e92ce: ci.yml run 52307527681 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:35.6699317Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:36.2247450Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:36.8719963Z #454 autobump/gguf-convert-pip 2342708: ci.yml run 51656202438 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:37.4359975Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:38.0771758Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:38.6923535Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:39.2415742Z #458 autobump/convert-pins dbadf68: ci.yml run 52271647125 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:39.8198519Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:40.4139060Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:41.0030631Z #461 autobump/devcontainer 1dc9ad1: ci.yml run 52259115204 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:41.6044246Z #462 autobump/gaudi-plugin 973d08d: ci.yml run 52265344778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:42.2294967Z #463 autobump/docs-build 57e2628: ci.yml run 51365117699 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:42.8293418Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:43.4985331Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1481319Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1530455Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1530876Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1553398Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1553677Z env:
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1555664Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:44.1555898Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:48.8462596Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T18:59:57.1673657Z #440 autobump/examples ea48ab2: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:05.3305302Z #441 autobump/flake 8e074a8: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:05.8922142Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:14.0826028Z #446 autobump/packaging-images 800b2dc: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:22.4513834Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:22.9708975Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:31.1518364Z #450 autobump/vllm-recipes 23e92ce: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:31.7218113Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:40.0767404Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:48.5958643Z #454 autobump/gguf-convert-pip 2342708: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:49.2399030Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:50.5072362Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:51.1031827Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:00:59.3778777Z #458 autobump/convert-pins dbadf68: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:00.0840973Z #459 autobump/sglang 1c04039: canary.yml run 52268766040 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:08.6726797Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:16.9799682Z #461 autobump/devcontainer 1dc9ad1: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:17.6250710Z #462 autobump/gaudi-plugin 973d08d: canary.yml run 52246828931 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:25.9365942Z #463 autobump/docs-build 57e2628: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:34.7536639Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:35.4749635Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:43.7695466Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2026-12-28T19:01:43.7722813Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52363621388 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-28T19:06:22Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52291785753
Conclusion: **failure**, created 2026-12-28T12:08:52Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-28T12:13:41.7290117Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-28T12:13:41.7290454Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-28T12:13:41.7324084Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-28T12:13:41.7324303Z env:
Report UNKNOWN STEP 2026-12-28T12:13:41.7328988Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-28T12:13:41.7334139Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-28T12:13:41.7334356Z   REF: main
Report UNKNOWN STEP 2026-12-28T12:13:41.7334525Z ##[endgroup]
Report UNKNOWN STEP 2026-12-28T12:13:41.7929621Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-28T12:13:41.7929820Z 
Report UNKNOWN STEP 2026-12-28T12:13:41.7929968Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-28T12:13:41.7930310Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-28T12:13:41.7931260Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-28T12:13:41.7932197Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7932897Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7934079Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-28T12:13:41.7935006Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 37s, cluster created in 9s, ready in 69s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-28T12:13:41.7935984Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-28T12:13:41.7937260Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-28T12:13:41.7938691Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-28T12:13:41.7939728Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7940386Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7940899Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7941481Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-28T12:13:41.7942126Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-28T12:13:41.7942666Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7943269Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-28T12:13:41.7943526Z 
Report UNKNOWN STEP 2026-12-28T12:13:41.7943735Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-28T12:13:41.7943984Z 
Report UNKNOWN STEP 2026-12-28T12:13:41.8112048Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-28T12:13:41.8112329Z with:
Report UNKNOWN STEP 2026-12-28T12:13:41.8112489Z   name: canary-result
Report UNKNOWN STEP 2026-12-28T12:13:41.8112678Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-28T12:13:41.8112874Z   retention-days: 30
Report UNKNOWN STEP 2026-12-28T12:13:41.8113233Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-28T12:13:41.8113441Z   compression-level: 6
Report UNKNOWN STEP 2026-12-28T12:13:41.8113615Z   overwrite: false
Report UNKNOWN STEP 2026-12-28T12:13:41.8113790Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-28T12:13:41.8113980Z   archive: true
Report UNKNOWN STEP 2026-12-28T12:13:41.8114144Z ##[endgroup]
Report UNKNOWN STEP 2026-12-28T12:13:41.9084029Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-28T12:13:41.9085081Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-28T12:13:41.9085601Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-28T12:13:42.1746841Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-28T12:13:42.1761800Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-28T12:13:42.3240427Z Uploaded bytes 2269
Report UNKNOWN STEP 2026-12-28T12:13:42.3618296Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-28T12:13:42.3618980Z SHA256 digest of uploaded artifact is 543836546509b9fd45976f867cc9307c0e41e0cd77eaeb9e860ee811890483d7
Report UNKNOWN STEP 2026-12-28T12:13:42.3619552Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-28T12:13:42.7712515Z Artifact canary-result successfully finalized. Artifact ID 18049780237
Report UNKNOWN STEP 2026-12-28T12:13:42.7713344Z Artifact canary-result has been successfully uploaded! Final size is 2269 bytes. Artifact ID is 18049780237
Report UNKNOWN STEP 2026-12-28T12:13:42.7716049Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/52291785753/artifacts/18049780237
Report UNKNOWN STEP 2026-12-28T12:13:42.7829376Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-28T12:13:42.7829600Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-28T12:13:42.7860925Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-28T12:13:42.7861129Z env:
Report UNKNOWN STEP 2026-12-28T12:13:42.7861281Z   RC: 1
Report UNKNOWN STEP 2026-12-28T12:13:42.7861443Z ##[endgroup]
Report UNKNOWN STEP 2026-12-28T12:13:42.7916162Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=52291785753 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-28T19:06:46Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/52243803895
Conclusion: **failure**, created 2026-12-28T06:58:25Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump flake, Bump dlstreamer, Bump images, Bump llama-cpp, Bump npu-umd, Bump k3s, Bump intel-plugins, Bump opt-in-manifests, Bump vllm-xpu, Bump vllm-cpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0394851Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0395234Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0395820Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0396279Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0396496Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0396897Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0397098Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0397313Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0397509Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:56.0397695Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:58.8547103Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:58.8838731Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.0583339Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.0656195Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.1797806Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.2374846Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.2536374Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 55.0 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.2604800Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.3605254Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.3613592Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7522723Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7716253Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7716533Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7717020Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7717421Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7717947Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7718501Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7718762Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7718991Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7719301Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7719569Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7719880Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7720378Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7720741Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7720974Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7721232Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7755270Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7755489Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7755661Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7755835Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7756019Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7756347Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7756876Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7757209Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7757775Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7758206Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7758419Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7758626Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7758814Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7759012Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7759200Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7761810Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7762070Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:15:59.7762355Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0362508Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0363431Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0364327Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0365172Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0366074Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-cpu UNKNOWN STEP 2026-12-28T07:16:07.0519362Z ##[error]Process completed with exit code 1.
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

## `stale:watchdog.yml`: no successful scheduled run within 7 h

Opened 2026-12-28T23:00:40Z, updated 2026-12-28T23:00:40Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/52295233783 at 2026-12-28T12:29:51Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

