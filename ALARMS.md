# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-14T15:06:44Z. 12 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 4d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-13T22:56:23Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (4d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 7d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-14T15:04:48Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (7d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 11d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-13T22:56:28Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (11d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 10d behind upstream with no open PR

Opened 2026-12-11T15:54:39Z, updated 2026-12-14T15:04:55Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.1.1 was published 2026-12-04T08:21:49Z (10d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 5d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-14T15:05:00Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (5d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-14T15:06:44Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.52, examples-langgraph 1.3.3, examples-langchain-openai 1.8.9 and 9 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 515dbe2a5860: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 2a4efda49371: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 807615998c104c3241b4149b17bd296835441894 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at ed9a4a4e579e: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at a14491c8ab4d: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at a86682e3ad26: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-13T22:57:05Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49145532923
Conclusion: **failure**, created 2026-12-13T18:14:32Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-13T18:19:23.9974109Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-13T18:19:23.9974818Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-13T18:19:23.9999639Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-13T18:19:24.0000207Z env:
Report UNKNOWN STEP 2026-12-13T18:19:24.0008693Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-13T18:19:24.0016684Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-13T18:19:24.0017203Z   REF: main
Report UNKNOWN STEP 2026-12-13T18:19:24.0017765Z ##[endgroup]
Report UNKNOWN STEP 2026-12-13T18:19:24.0570872Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-13T18:19:24.0571313Z 
Report UNKNOWN STEP 2026-12-13T18:19:24.0571600Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-13T18:19:24.0572184Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-13T18:19:24.0573634Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-13T18:19:24.0575199Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0576431Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0578266Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-13T18:19:24.0579787Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 43s, cluster created in 9s, ready in 70s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-13T18:19:24.0581775Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-13T18:19:24.0583885Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-13T18:19:24.0586221Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-13T18:19:24.0588271Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0589356Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0590246Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0591343Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-13T18:19:24.0592506Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-13T18:19:24.0593452Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0594357Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-13T18:19:24.0594801Z 
Report UNKNOWN STEP 2026-12-13T18:19:24.0595224Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-13T18:19:24.0595681Z 
Report UNKNOWN STEP 2026-12-13T18:19:24.0759470Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-13T18:19:24.0760112Z with:
Report UNKNOWN STEP 2026-12-13T18:19:24.0760523Z   name: canary-result
Report UNKNOWN STEP 2026-12-13T18:19:24.0760959Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-13T18:19:24.0761420Z   retention-days: 30
Report UNKNOWN STEP 2026-12-13T18:19:24.0761867Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-13T18:19:24.0762350Z   compression-level: 6
Report UNKNOWN STEP 2026-12-13T18:19:24.0762801Z   overwrite: false
Report UNKNOWN STEP 2026-12-13T18:19:24.0763249Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-13T18:19:24.0763773Z   archive: true
Report UNKNOWN STEP 2026-12-13T18:19:24.0764210Z ##[endgroup]
Report UNKNOWN STEP 2026-12-13T18:19:24.1990479Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-13T18:19:24.2004253Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-13T18:19:24.2009548Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-13T18:19:24.4009106Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-13T18:19:24.4036746Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-13T18:19:24.4582668Z Uploaded bytes 2271
Report UNKNOWN STEP 2026-12-13T18:19:24.4680280Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-13T18:19:24.4681764Z SHA256 digest of uploaded artifact is f5e5d12ef0cdeea37d3a4b9631edc6643327f480d9e297667dbc9e39bf5f6e4e
Report UNKNOWN STEP 2026-12-13T18:19:24.4682907Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-13T18:19:24.8174604Z Artifact canary-result successfully finalized. Artifact ID 16689951035
Report UNKNOWN STEP 2026-12-13T18:19:24.8178012Z Artifact canary-result has been successfully uploaded! Final size is 2271 bytes. Artifact ID is 16689951035
Report UNKNOWN STEP 2026-12-13T18:19:24.8178825Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/49145532923/artifacts/16689951035
Report UNKNOWN STEP 2026-12-13T18:19:24.8288651Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-13T18:19:24.8289170Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-13T18:19:24.8312001Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-13T18:19:24.8312468Z env:
Report UNKNOWN STEP 2026-12-13T18:19:24.8312966Z   RC: 1
Report UNKNOWN STEP 2026-12-13T18:19:24.8313389Z ##[endgroup]
Report UNKNOWN STEP 2026-12-13T18:19:24.8366829Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49145532923 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-14T15:06:04Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49310076065
Conclusion: **failure**, created 2026-12-14T14:32:19Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump dlstreamer, Bump digests, Bump cuda-test, Bump k3s, Bump images, Bump llama-cpp, Bump intel-plugins, Bump npu-umd, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu Bump 2026-12-14T14:54:56.2679930Z   REASON: 
Bump vllm-cpu Bump 2026-12-14T14:54:56.2680131Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu Bump 2026-12-14T14:54:56.2680445Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu Bump 2026-12-14T14:54:56.2680784Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu Bump 2026-12-14T14:54:56.2681094Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu Bump 2026-12-14T14:54:56.2681644Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu Bump 2026-12-14T14:54:56.2682087Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu Bump 2026-12-14T14:54:56.2682286Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu Bump 2026-12-14T14:54:56.2682505Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu Bump 2026-12-14T14:54:56.2682693Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu Bump 2026-12-14T14:54:56.2682890Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu Bump 2026-12-14T14:54:56.2683077Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu Bump 2026-12-14T14:54:56.2685488Z   GH_TOKEN: ***
Bump vllm-cpu Bump 2026-12-14T14:54:56.2685738Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu Bump 2026-12-14T14:54:56.2686010Z ##[endgroup]
Bump vllm-cpu Bump 2026-12-14T14:55:33.3339492Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu Bump 2026-12-14T14:55:33.3340425Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu Bump 2026-12-14T14:55:33.3341127Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu Bump 2026-12-14T14:55:33.3341920Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu Bump 2026-12-14T14:55:33.3342544Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu Bump 2026-12-14T14:55:33.3495391Z ##[error]Process completed with exit code 1.
Bump vllm-xpu Bump ﻿2026-12-14T14:55:44.7717531Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu Bump 2026-12-14T14:55:44.7717906Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7718193Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7718704Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7719384Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7720108Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7720457Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7720749Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7721146Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7721500Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7721904Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7722523Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7723032Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7723331Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7723659Z ^[[36;1mfi^[[0m
Bump vllm-xpu Bump 2026-12-14T14:55:44.7760586Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu Bump 2026-12-14T14:55:44.7760879Z env:
Bump vllm-xpu Bump 2026-12-14T14:55:44.7761091Z   GROUP: vllm-xpu
Bump vllm-xpu Bump 2026-12-14T14:55:44.7761318Z   REASON: 
Bump vllm-xpu Bump 2026-12-14T14:55:44.7761560Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu Bump 2026-12-14T14:55:44.7761983Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu Bump 2026-12-14T14:55:44.7762431Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu Bump 2026-12-14T14:55:44.7762852Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu Bump 2026-12-14T14:55:44.7763584Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu Bump 2026-12-14T14:55:44.7764146Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu Bump 2026-12-14T14:55:44.7764592Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu Bump 2026-12-14T14:55:44.7764868Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu Bump 2026-12-14T14:55:44.7765120Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu Bump 2026-12-14T14:55:44.7765385Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu Bump 2026-12-14T14:55:44.7765634Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu Bump 2026-12-14T14:55:44.7768641Z   GH_TOKEN: ***
Bump vllm-xpu Bump 2026-12-14T14:55:44.7768962Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu Bump 2026-12-14T14:55:44.7769316Z ##[endgroup]
Bump vllm-xpu Bump 2026-12-14T14:56:21.6851005Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu Bump 2026-12-14T14:56:21.6852200Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu Bump 2026-12-14T14:56:21.6853094Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu Bump 2026-12-14T14:56:21.6854077Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu Bump 2026-12-14T14:56:21.6855248Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu Bump 2026-12-14T14:56:21.7043185Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49310076065 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-14T08:17:46Z, updated 2026-12-14T08:17:46Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/49187952730 at 2026-12-14T00:53:07Z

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

