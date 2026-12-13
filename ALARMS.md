# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-13T05:10:14Z. 11 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 3d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-13T05:08:45Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (3d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 10d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-13T05:08:49Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (10d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 8d behind upstream with no open PR

Opened 2026-12-11T15:54:39Z, updated 2026-12-12T10:14:30Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.1.1 was published 2026-12-04T08:21:49Z (8d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 3d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-13T05:08:54Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (3d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-13T05:10:14Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.52, examples-langgraph 1.3.3, examples-langchain-openai 1.8.9 and 9 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 257444832a39: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs d80303f81960ce9fb2a936d5346dc2d84b847b6f (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at 5c2813cae608: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 2a4efda49371: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 1bea2252c77e7e8effaad2f3d7242f8495391586 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at cec56a013687: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at c3c9fb199ce6: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 8f6f73b0b6bc: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-13T03:19:37Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49011974171
Conclusion: **failure**, created 2026-12-12T18:46:00Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-12T18:55:24.2327649Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-12T18:55:24.2328013Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-12T18:55:24.2359133Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-12T18:55:24.2359374Z env:
Report UNKNOWN STEP 2026-12-12T18:55:24.2364707Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-12T18:55:24.2370134Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-12T18:55:24.2370369Z   REF: main
Report UNKNOWN STEP 2026-12-12T18:55:24.2370538Z ##[endgroup]
Report UNKNOWN STEP 2026-12-12T18:55:24.2822192Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-12T18:55:24.2822550Z 
Report UNKNOWN STEP 2026-12-12T18:55:24.2822798Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-12T18:55:24.2823152Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-12T18:55:24.2824357Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-12T18:55:24.2825404Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2826166Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2827258Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-12T18:55:24.2828296Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 37s, cluster created in 9s, ready in 69s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-12T18:55:24.2829376Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-12T18:55:24.2830762Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-12T18:55:24.2832366Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-12T18:55:24.2833602Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2834314Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2834895Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2835533Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-12T18:55:24.2836247Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-12T18:55:24.2836845Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2837358Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-12T18:55:24.2837641Z 
Report UNKNOWN STEP 2026-12-12T18:55:24.2837875Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-12T18:55:24.2838188Z 
Report UNKNOWN STEP 2026-12-12T18:55:24.2961105Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-12T18:55:24.2961451Z with:
Report UNKNOWN STEP 2026-12-12T18:55:24.2961626Z   name: canary-result
Report UNKNOWN STEP 2026-12-12T18:55:24.2961827Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-12T18:55:24.2962036Z   retention-days: 30
Report UNKNOWN STEP 2026-12-12T18:55:24.2962231Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-12T18:55:24.2962427Z   compression-level: 6
Report UNKNOWN STEP 2026-12-12T18:55:24.2962619Z   overwrite: false
Report UNKNOWN STEP 2026-12-12T18:55:24.2962811Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-12T18:55:24.2963025Z   archive: true
Report UNKNOWN STEP 2026-12-12T18:55:24.2963327Z ##[endgroup]
Report UNKNOWN STEP 2026-12-12T18:55:24.3965342Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-12T18:55:24.3982263Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-12T18:55:24.3983342Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-12T18:55:24.6790932Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-12T18:55:24.6815389Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-12T18:55:24.8193632Z Uploaded bytes 2269
Report UNKNOWN STEP 2026-12-12T18:55:24.8549485Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-12T18:55:24.8550246Z SHA256 digest of uploaded artifact is 31a8d9390220aab6fb983da3dc4e224d900bca8c62e456ba444c21cabf0ea1f1
Report UNKNOWN STEP 2026-12-12T18:55:24.8550790Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-12T18:55:25.3755849Z Artifact canary-result successfully finalized. Artifact ID 16633362040
Report UNKNOWN STEP 2026-12-12T18:55:25.3756674Z Artifact canary-result has been successfully uploaded! Final size is 2269 bytes. Artifact ID is 16633362040
Report UNKNOWN STEP 2026-12-12T18:55:25.3758630Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/49011974171/artifacts/16633362040
Report UNKNOWN STEP 2026-12-12T18:55:25.3881080Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-12T18:55:25.3881322Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-12T18:55:25.3910206Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-12T18:55:25.3910412Z env:
Report UNKNOWN STEP 2026-12-12T18:55:25.3910578Z   RC: 1
Report UNKNOWN STEP 2026-12-12T18:55:25.3910751Z ##[endgroup]
Report UNKNOWN STEP 2026-12-12T18:55:25.3961483Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49011974171 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-13T05:09:47Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49067839472
Conclusion: **failure**, created 2026-12-13T04:41:10Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump images, Bump cuda-test, Bump dlstreamer, Bump digests, Bump k3s, Bump intel-plugins, Bump llama-cpp, Bump npu-umd, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu Bump 2026-12-13T05:00:25.2343545Z   REASON: 
Bump vllm-cpu Bump 2026-12-13T05:00:25.2343827Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu Bump 2026-12-13T05:00:25.2344199Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu Bump 2026-12-13T05:00:25.2344577Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu Bump 2026-12-13T05:00:25.2344943Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu Bump 2026-12-13T05:00:25.2345690Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu Bump 2026-12-13T05:00:25.2346186Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu Bump 2026-12-13T05:00:25.2346439Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu Bump 2026-12-13T05:00:25.2346715Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu Bump 2026-12-13T05:00:25.2346969Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu Bump 2026-12-13T05:00:25.2347235Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu Bump 2026-12-13T05:00:25.2347488Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu Bump 2026-12-13T05:00:25.2349706Z   GH_TOKEN: ***
Bump vllm-cpu Bump 2026-12-13T05:00:25.2349993Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu Bump 2026-12-13T05:00:25.2350309Z ##[endgroup]
Bump vllm-cpu Bump 2026-12-13T05:01:06.1386887Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu Bump 2026-12-13T05:01:06.1388020Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu Bump 2026-12-13T05:01:06.1388750Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu Bump 2026-12-13T05:01:06.1389503Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu Bump 2026-12-13T05:01:06.1390156Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu Bump 2026-12-13T05:01:06.1558072Z ##[error]Process completed with exit code 1.
Bump vllm-xpu Bump ﻿2026-12-13T05:01:21.1148142Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu Bump 2026-12-13T05:01:21.1148442Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1148670Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1149079Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1149615Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1150177Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1150441Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1150669Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1150969Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1151423Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1151736Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1152212Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1152615Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1152845Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1153099Z ^[[36;1mfi^[[0m
Bump vllm-xpu Bump 2026-12-13T05:01:21.1182984Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu Bump 2026-12-13T05:01:21.1183210Z env:
Bump vllm-xpu Bump 2026-12-13T05:01:21.1183378Z   GROUP: vllm-xpu
Bump vllm-xpu Bump 2026-12-13T05:01:21.1183556Z   REASON: 
Bump vllm-xpu Bump 2026-12-13T05:01:21.1183739Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu Bump 2026-12-13T05:01:21.1184065Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu Bump 2026-12-13T05:01:21.1184414Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu Bump 2026-12-13T05:01:21.1184737Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu Bump 2026-12-13T05:01:21.1185307Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu Bump 2026-12-13T05:01:21.1185749Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu Bump 2026-12-13T05:01:21.1185958Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu Bump 2026-12-13T05:01:21.1186166Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu Bump 2026-12-13T05:01:21.1186357Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu Bump 2026-12-13T05:01:21.1186552Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu Bump 2026-12-13T05:01:21.1186753Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu Bump 2026-12-13T05:01:21.1189148Z   GH_TOKEN: ***
Bump vllm-xpu Bump 2026-12-13T05:01:21.1189409Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu Bump 2026-12-13T05:01:21.1189685Z ##[endgroup]
Bump vllm-xpu Bump 2026-12-13T05:02:00.8223225Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu Bump 2026-12-13T05:02:00.8224594Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu Bump 2026-12-13T05:02:00.8225622Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu Bump 2026-12-13T05:02:00.8226861Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu Bump 2026-12-13T05:02:00.8227802Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu Bump 2026-12-13T05:02:00.8382260Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49067839472 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-13T03:19:22Z, updated 2026-12-13T03:19:22Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/49017286968 at 2026-12-12T19:37:54Z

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

