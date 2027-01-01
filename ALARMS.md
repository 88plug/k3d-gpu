# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2027-01-01T20:30:00Z. 14 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 23d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2027-01-01T20:29:36Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (23d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 25d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2027-01-01T20:29:42Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (25d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 16d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2027-01-01T20:29:48Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (16d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 23d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2027-01-01T20:29:54Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (23d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 23d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2027-01-01T20:30:00Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (23d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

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

Opened 2026-12-26T00:06:47Z, updated 2027-01-01T18:33:51Z.

The latest scheduled run of `bot-sweep.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/53172548035
Conclusion: **failure**, created 2027-01-01T17:22:04Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: CI on bot PRs
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1193122Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1275765Z ##[group]Run hack/bot-ci-dispatch
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1276081Z ^[[36;1mhack/bot-ci-dispatch^[[0m
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1304108Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1304368Z env:
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1306386Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:30.1306674Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:34.6107790Z #438 autobump/digests 78e089b: ci.yml run 46125807932 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:35.2772788Z #440 autobump/examples b75f07e: ci.yml run 53032092313 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:35.8218370Z #441 autobump/flake 07243ab: ci.yml run 52927848865 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:36.3762595Z #443 autobump/host-intel c35de65: ci.yml run 50852441301 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:36.9437190Z #446 autobump/packaging-images ef458c5: ci.yml run 53035424439 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:37.5748804Z #448 autobump/tools bc7ed89: ci.yml run 50182748017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:38.1586072Z #449 autobump/vllm-cpu e57476f: ci.yml run 44890248118 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:38.8139351Z #450 autobump/vllm-recipes d2937d6: ci.yml run 53109790253 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:39.4535930Z #451 autobump/vllm-xpu 969edfe: ci.yml run 44894308830 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:40.0308048Z #453 autobump/images 8074bc5: ci.yml run 46078352101 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:40.6746196Z #454 autobump/gguf-convert-pip 08fc9e2: ci.yml run 52837217281 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:41.3156352Z #455 autobump/nri 118230e: ci.yml run 51659099536 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:41.9362636Z #456 autobump/opt-in-manifests 5538acc: ci.yml run 45718158557 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:42.5840588Z #457 autobump/intel-plugins 415f86d: ci.yml run 46242284534 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:43.1369378Z #458 autobump/convert-pins b758c7e: ci.yml run 53107634484 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:43.7386722Z #459 autobump/sglang 1c04039: ci.yml run 46576461778 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:44.3111920Z #460 autobump/telemetry 1b68f9c: ci.yml run 51086856184 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:45.0702544Z #461 autobump/devcontainer 766511f: ci.yml run 52935364489 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:45.6492396Z #462 autobump/gaudi-plugin bfd356e: ci.yml run 53114169110 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:46.2345048Z #463 autobump/docs-build f5d1f6f: ci.yml run 52368529973 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:46.7914175Z #464 autobump/hf-console-fallback 04f589d: ci.yml run 50848796105 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:47.3646618Z #465 autobump/nvctk d129cb7: ci.yml run 49600991146 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:47.9978807Z #466 autobump/ppa ddc9461: ci.yml run 49784680511 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0016861Z ##[group]Run hack/bot-ci-dispatch --workflow canary.yml
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0017259Z ^[[36;1mhack/bot-ci-dispatch --workflow canary.yml^[[0m
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0046091Z shell: /usr/bin/bash -e {0}
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0046359Z env:
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0048631Z   GH_TOKEN: ***
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:48.0048851Z ##[endgroup]
CI on bot PRs UNKNOWN STEP 2027-01-01T17:22:52.6683773Z #438 autobump/digests 78e089b: canary.yml run 46125831631 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:01.3311034Z #440 autobump/examples b75f07e: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:10.0766714Z #441 autobump/flake 07243ab: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:10.6123384Z #443 autobump/host-intel c35de65: canary.yml run 50842975579 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:19.3444718Z #446 autobump/packaging-images ef458c5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:27.9285020Z #448 autobump/tools bc7ed89: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:28.5400688Z #449 autobump/vllm-cpu e57476f: canary.yml run 44882137491 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:37.1437168Z #450 autobump/vllm-recipes d2937d6: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:37.7125500Z #451 autobump/vllm-xpu 969edfe: canary.yml run 44883802049 at the head is completed/success; nothing to do
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:46.5100026Z #453 autobump/images 8074bc5: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:55.1819950Z #454 autobump/gguf-convert-pip 08fc9e2: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:55.8617673Z #455 autobump/nri 118230e: canary.yml run 51652059390 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:57.2169638Z #456 autobump/opt-in-manifests 5538acc: error: re-running run 45710455941 failed: run 45710455941 cannot be rerun; Unable to retry this workflow run because it was created over a month ago 
CI on bot PRs UNKNOWN STEP 2027-01-01T17:23:57.7716017Z #457 autobump/intel-plugins 415f86d: canary.yml run 46240994642 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:06.3614246Z #458 autobump/convert-pins b758c7e: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:07.0389777Z #459 autobump/sglang 1c04039: canary.yml run 52268766040 is failure (attempt 1); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:15.8532775Z #460 autobump/telemetry 1b68f9c: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:24.3641869Z #461 autobump/devcontainer 766511f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:24.9771258Z #462 autobump/gaudi-plugin bfd356e: canary.yml run 53107818017 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:33.7096567Z #463 autobump/docs-build f5d1f6f: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:42.7956589Z #464 autobump/hf-console-fallback 04f589d: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:43.3562270Z #465 autobump/nvctk d129cb7: canary.yml run 49571545091 is failure (attempt 2); left for review
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:51.9305066Z #466 autobump/ppa ddc9461: the policy maps no canary engine; no canary
CI on bot PRs UNKNOWN STEP 2027-01-01T17:24:51.9326560Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `bot-sweep.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=53172548035 -->

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2027-01-01T17:31:41Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/53133277609
Conclusion: **failure**, created 2027-01-01T11:39:57Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2027-01-01T11:44:11.5751274Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2027-01-01T11:44:11.5751636Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2027-01-01T11:44:11.5812714Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2027-01-01T11:44:11.5812949Z env:
Report UNKNOWN STEP 2027-01-01T11:44:11.5818182Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2027-01-01T11:44:11.5823927Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2027-01-01T11:44:11.5824163Z   REF: main
Report UNKNOWN STEP 2027-01-01T11:44:11.5824338Z ##[endgroup]
Report UNKNOWN STEP 2027-01-01T11:44:11.6305422Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2027-01-01T11:44:11.6305733Z 
Report UNKNOWN STEP 2027-01-01T11:44:11.6305978Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2027-01-01T11:44:11.6306470Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2027-01-01T11:44:11.6308026Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2027-01-01T11:44:11.6309119Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6309867Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6310960Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2027-01-01T11:44:11.6311975Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 38s, cluster created in 10s, ready in 72s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2027-01-01T11:44:11.6313050Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2027-01-01T11:44:11.6314611Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2027-01-01T11:44:11.6316167Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2027-01-01T11:44:11.6317317Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6318039Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6318584Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6319234Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2027-01-01T11:44:11.6319929Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2027-01-01T11:44:11.6320507Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6321002Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2027-01-01T11:44:11.6321277Z 
Report UNKNOWN STEP 2027-01-01T11:44:11.6321500Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2027-01-01T11:44:11.6321763Z 
Report UNKNOWN STEP 2027-01-01T11:44:11.6459909Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2027-01-01T11:44:11.6460219Z with:
Report UNKNOWN STEP 2027-01-01T11:44:11.6460390Z   name: canary-result
Report UNKNOWN STEP 2027-01-01T11:44:11.6460583Z   path: canary-result.json
Report UNKNOWN STEP 2027-01-01T11:44:11.6460786Z   retention-days: 30
Report UNKNOWN STEP 2027-01-01T11:44:11.6460974Z   if-no-files-found: warn
Report UNKNOWN STEP 2027-01-01T11:44:11.6461169Z   compression-level: 6
Report UNKNOWN STEP 2027-01-01T11:44:11.6461355Z   overwrite: false
Report UNKNOWN STEP 2027-01-01T11:44:11.6461541Z   include-hidden-files: false
Report UNKNOWN STEP 2027-01-01T11:44:11.6461743Z   archive: true
Report UNKNOWN STEP 2027-01-01T11:44:11.6461928Z ##[endgroup]
Report UNKNOWN STEP 2027-01-01T11:44:11.7461062Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2027-01-01T11:44:11.7467215Z Artifact name is valid!
Report UNKNOWN STEP 2027-01-01T11:44:11.7467753Z Root directory input is valid!
Report UNKNOWN STEP 2027-01-01T11:44:11.9971242Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2027-01-01T11:44:11.9996682Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2027-01-01T11:44:12.1636366Z Uploaded bytes 2282
Report UNKNOWN STEP 2027-01-01T11:44:12.2039024Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2027-01-01T11:44:12.2039987Z SHA256 digest of uploaded artifact is 3acb662bd354be4c7dc08ac410a6226e4e768084c4913dc53219180ef9ae7ef1
Report UNKNOWN STEP 2027-01-01T11:44:12.2040840Z Finalizing artifact upload
Report UNKNOWN STEP 2027-01-01T11:44:12.5982097Z Artifact canary-result successfully finalized. Artifact ID 18399900726
Report UNKNOWN STEP 2027-01-01T11:44:12.5982806Z Artifact canary-result has been successfully uploaded! Final size is 2282 bytes. Artifact ID is 18399900726
Report UNKNOWN STEP 2027-01-01T11:44:12.5985252Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/53133277609/artifacts/18399900726
Report UNKNOWN STEP 2027-01-01T11:44:12.6106930Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2027-01-01T11:44:12.6107182Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2027-01-01T11:44:12.6144799Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2027-01-01T11:44:12.6145009Z env:
Report UNKNOWN STEP 2027-01-01T11:44:12.6145174Z   RC: 1
Report UNKNOWN STEP 2027-01-01T11:44:12.6145347Z ##[endgroup]
Report UNKNOWN STEP 2027-01-01T11:44:12.6208205Z ##[error]Process completed with exit code 1.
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

Opened 2027-01-01T17:32:03Z, updated 2027-01-01T17:32:03Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/53124308311 at 2027-01-01T10:15:23Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

