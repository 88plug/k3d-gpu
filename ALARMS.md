# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-11T20:04:27Z. 10 open.

## `blind-spot:k3s`: k3s is 8d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-10T23:36:29Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (8d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 7d behind upstream with no open PR

Opened 2026-12-11T15:54:39Z, updated 2026-12-11T15:54:39Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.1.1 was published 2026-12-04T08:21:49Z (7d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-11T15:56:13Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.51, examples-langgraph 1.3.2, examples-langchain-openai 1.8.8 and 9 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 64bffbf167eb: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/446 chore(packaging-images): image:packaging-images:goreleaser/nfpm:v2.49.0 v2.49.1, image:packaging-images:debian:trixie-slim trixie-slim, image:packaging-images:ghcr.io/homebrew/brew:7.0.13 7.0.21 and 1 more (`autobump/packaging-images`, open since 2026-11-19T21:16:13Z): ci.yml at 74aaa4292fdc: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 2a4efda49371: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 8eaeb5ac6c8db00ee99ce8f2acb0cab4fb937472 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 39a88450a280: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 059d9c04b187: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/460 chore(telemetry): prometheus v3.17.0, dcgm-exporter 4.8.0-4.10.0 (`autobump/telemetry`, open since 2026-12-01T02:56:51Z): ci.yml at b9ae715489fc: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 7ea2745d152c: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-10T23:36:57Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48619829210
Conclusion: **failure**, created 2026-12-10T18:44:47Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-10T18:49:29.3565918Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:29.3566709Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:29.3597237Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-10T18:49:29.3597850Z env:
Report UNKNOWN STEP 2026-12-10T18:49:29.3606860Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-10T18:49:29.3615764Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-10T18:49:29.3616353Z   REF: main
Report UNKNOWN STEP 2026-12-10T18:49:29.3616880Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:29.4424332Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-10T18:49:29.4425242Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4426077Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-10T18:49:29.4427541Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-10T18:49:29.4430398Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-10T18:49:29.4433606Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4435821Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4438911Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-10T18:49:29.4442028Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 40s, cluster created in 11s, ready in 71s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-10T18:49:29.4444930Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-10T18:49:29.4449476Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-10T18:49:29.4455353Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-10T18:49:29.4459253Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4461639Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4463275Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4465301Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-10T18:49:29.4467779Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-10T18:49:29.4469715Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4471583Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4472499Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4473366Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-10T18:49:29.4474194Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4655395Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-10T18:49:29.4656124Z with:
Report UNKNOWN STEP 2026-12-10T18:49:29.4656602Z   name: canary-result
Report UNKNOWN STEP 2026-12-10T18:49:29.4657090Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-10T18:49:29.4657614Z   retention-days: 30
Report UNKNOWN STEP 2026-12-10T18:49:29.4658538Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-10T18:49:29.4659075Z   compression-level: 6
Report UNKNOWN STEP 2026-12-10T18:49:29.4659585Z   overwrite: false
Report UNKNOWN STEP 2026-12-10T18:49:29.4660075Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-10T18:49:29.4660541Z   archive: true
Report UNKNOWN STEP 2026-12-10T18:49:29.4661334Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:29.6102729Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-10T18:49:29.6115642Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-10T18:49:29.6125318Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-10T18:49:29.8374364Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-10T18:49:29.8413509Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-10T18:49:29.9094546Z Uploaded bytes 2267
Report UNKNOWN STEP 2026-12-10T18:49:29.9236803Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-10T18:49:29.9238437Z SHA256 digest of uploaded artifact is af8cc7e233a08403affef62279dcc9138d9b2de99cbd7f4b7f65c887611056e7
Report UNKNOWN STEP 2026-12-10T18:49:29.9239364Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-10T18:49:30.3047536Z Artifact canary-result successfully finalized. Artifact ID 16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3049285Z Artifact canary-result has been successfully uploaded! Final size is 2267 bytes. Artifact ID is 16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3051276Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/48619829210/artifacts/16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3173705Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-10T18:49:30.3174329Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:30.3196541Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-10T18:49:30.3197110Z env:
Report UNKNOWN STEP 2026-12-10T18:49:30.3197638Z   RC: 1
Report UNKNOWN STEP 2026-12-10T18:49:30.3198107Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:30.3255997Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48619829210 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-11T15:55:35Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48813213246
Conclusion: **failure**, created 2026-12-11T15:24:45Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump dlstreamer, Bump cuda-test, Bump images, Bump digests, Bump intel-plugins, Bump npu-umd, Bump k3s, Bump llama-cpp, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu Bump 2026-12-11T15:45:23.4683181Z   REASON: 
Bump vllm-cpu Bump 2026-12-11T15:45:23.4683396Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu Bump 2026-12-11T15:45:23.4683812Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu Bump 2026-12-11T15:45:23.4684270Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu Bump 2026-12-11T15:45:23.4684679Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu Bump 2026-12-11T15:45:23.4685408Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu Bump 2026-12-11T15:45:23.4685975Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu Bump 2026-12-11T15:45:23.4686436Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu Bump 2026-12-11T15:45:23.4686707Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu Bump 2026-12-11T15:45:23.4686936Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu Bump 2026-12-11T15:45:23.4687182Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu Bump 2026-12-11T15:45:23.4687416Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu Bump 2026-12-11T15:45:23.4690114Z   GH_TOKEN: ***
Bump vllm-cpu Bump 2026-12-11T15:45:23.4690435Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu Bump 2026-12-11T15:45:23.4690787Z ##[endgroup]
Bump vllm-cpu Bump 2026-12-11T15:45:59.6994210Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu Bump 2026-12-11T15:45:59.6995421Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu Bump 2026-12-11T15:45:59.6996595Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu Bump 2026-12-11T15:45:59.6997621Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu Bump 2026-12-11T15:45:59.6998455Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu Bump 2026-12-11T15:45:59.7169509Z ##[error]Process completed with exit code 1.
Bump vllm-xpu Bump ﻿2026-12-11T15:46:18.2259356Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu Bump 2026-12-11T15:46:18.2259717Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2260118Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2260572Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2261136Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2261660Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2261966Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2262264Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2262612Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2263154Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2263511Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2264048Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2264528Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2264830Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2265135Z ^[[36;1mfi^[[0m
Bump vllm-xpu Bump 2026-12-11T15:46:18.2286209Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu Bump 2026-12-11T15:46:18.2286541Z env:
Bump vllm-xpu Bump 2026-12-11T15:46:18.2286787Z   GROUP: vllm-xpu
Bump vllm-xpu Bump 2026-12-11T15:46:18.2287032Z   REASON: 
Bump vllm-xpu Bump 2026-12-11T15:46:18.2287286Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu Bump 2026-12-11T15:46:18.2287947Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu Bump 2026-12-11T15:46:18.2288356Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu Bump 2026-12-11T15:46:18.2288755Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu Bump 2026-12-11T15:46:18.2289355Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu Bump 2026-12-11T15:46:18.2289838Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu Bump 2026-12-11T15:46:18.2290133Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu Bump 2026-12-11T15:46:18.2290413Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu Bump 2026-12-11T15:46:18.2290650Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu Bump 2026-12-11T15:46:18.2290931Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu Bump 2026-12-11T15:46:18.2291177Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu Bump 2026-12-11T15:46:18.2293658Z   GH_TOKEN: ***
Bump vllm-xpu Bump 2026-12-11T15:46:18.2293959Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu Bump 2026-12-11T15:46:18.2294262Z ##[endgroup]
Bump vllm-xpu Bump 2026-12-11T15:46:56.3091972Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu Bump 2026-12-11T15:46:56.3093578Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu Bump 2026-12-11T15:46:56.3094650Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu Bump 2026-12-11T15:46:56.3096361Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu Bump 2026-12-11T15:46:56.3098036Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu Bump 2026-12-11T15:46:56.3269486Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48813213246 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-11T20:04:20Z, updated 2026-12-11T20:04:20Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48752088011 at 2026-12-11T09:13:42Z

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

Opened 2026-12-11T15:55:44Z, updated 2026-12-11T15:55:44Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48709136482 at 2026-12-11T03:53:23Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

