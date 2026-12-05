# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-05T10:48:07Z. 8 open.

## `blind-spot:ovms`: ovms is 4d behind upstream with no open PR

Opened 2026-12-04T08:23:37Z, updated 2026-12-04T21:28:15Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (4d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-05T08:33:15Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.50, examples-langgraph 1.2.25, examples-langchain-openai 1.8.7 and 8 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 1e72a9ad8e55: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): ci-chrome 158.0.8127.107, ci-helm4 v4.3.2, ci-shellcheck v0.12.0 and 3 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at f18398706919: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 1a0b0ca3dd6e32bd9e21c730da647481b63c4aa9 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at e75b101d39ea: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.3.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 7389bbbe3d9f: pull_request action_required, workflow_dispatch in_progress

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-04T08:24:09Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47268443847
Conclusion: **failure**, created 2026-12-04T04:41:43Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-04T04:51:38.4252703Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-04T04:51:38.4253312Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-04T04:51:38.4290842Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-04T04:51:38.4291216Z env:
Report UNKNOWN STEP 2026-12-04T04:51:38.4301177Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-04T04:51:38.4311423Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-04T04:51:38.4311797Z   REF: main
Report UNKNOWN STEP 2026-12-04T04:51:38.4312058Z ##[endgroup]
Report UNKNOWN STEP 2026-12-04T04:51:38.5089475Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-04T04:51:38.5089916Z 
Report UNKNOWN STEP 2026-12-04T04:51:38.5090306Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-04T04:51:38.5091032Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-04T04:51:38.5093753Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-04T04:51:38.5097267Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5099872Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5103561Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-04T04:51:38.5106971Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 38s, cluster created in 8s, ready in 68s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-04T04:51:38.5110195Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-04T04:51:38.5115241Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-04T04:51:38.5120326Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-04T04:51:38.5124244Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5126465Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5128145Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5130231Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-04T04:51:38.5132560Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-04T04:51:38.5134712Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5136408Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-04T04:51:38.5137364Z 
Report UNKNOWN STEP 2026-12-04T04:51:38.5138075Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-04T04:51:38.5138942Z 
Report UNKNOWN STEP 2026-12-04T04:51:38.5297339Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-04T04:51:38.5297894Z with:
Report UNKNOWN STEP 2026-12-04T04:51:38.5298172Z   name: canary-result
Report UNKNOWN STEP 2026-12-04T04:51:38.5298490Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-04T04:51:38.5298818Z   retention-days: 30
Report UNKNOWN STEP 2026-12-04T04:51:38.5299122Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-04T04:51:38.5299433Z   compression-level: 6
Report UNKNOWN STEP 2026-12-04T04:51:38.5299729Z   overwrite: false
Report UNKNOWN STEP 2026-12-04T04:51:38.5300031Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-04T04:51:38.5300356Z   archive: true
Report UNKNOWN STEP 2026-12-04T04:51:38.5319313Z ##[endgroup]
Report UNKNOWN STEP 2026-12-04T04:51:38.6770123Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-04T04:51:38.6797185Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-04T04:51:38.6801728Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-04T04:51:38.8731317Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-04T04:51:38.8777110Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-04T04:51:38.9599753Z Uploaded bytes 2279
Report UNKNOWN STEP 2026-12-04T04:51:38.9778436Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-04T04:51:38.9780039Z SHA256 digest of uploaded artifact is 390d490d3494140ddcbdf2edb67694b85f969dd5e9d23d356b0585f001c12699
Report UNKNOWN STEP 2026-12-04T04:51:38.9781468Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-04T04:51:39.3246043Z Artifact canary-result successfully finalized. Artifact ID 15810747287
Report UNKNOWN STEP 2026-12-04T04:51:39.3247637Z Artifact canary-result has been successfully uploaded! Final size is 2279 bytes. Artifact ID is 15810747287
Report UNKNOWN STEP 2026-12-04T04:51:39.3250319Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/47268443847/artifacts/15810747287
Report UNKNOWN STEP 2026-12-04T04:51:39.3397487Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-04T04:51:39.3397885Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-04T04:51:39.3431837Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-04T04:51:39.3432229Z env:
Report UNKNOWN STEP 2026-12-04T04:51:39.3432521Z   RC: 1
Report UNKNOWN STEP 2026-12-04T04:51:39.3432826Z ##[endgroup]
Report UNKNOWN STEP 2026-12-04T04:51:39.3498014Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47268443847 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-05T10:48:01Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47497126020
Conclusion: **failure**, created 2026-12-05T08:03:25Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump images, Bump digests, Bump llama-cpp, Bump intel-plugins, Bump k3s, Bump flake, Bump npu-umd, Bump ovms, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7965483Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7965963Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7966711Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7967283Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7967531Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7967767Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7967995Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7968240Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7968478Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:46.7968902Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.5582801Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.5978818Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.6425259Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.6499010Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.6613531Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.6808310Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.6967822Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 61.7 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.7053794Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.8266131Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:49.8277260Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3367819Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3604818Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3605160Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3605422Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3605906Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3606552Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3607222Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3607547Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3607816Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3608192Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3608742Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3609229Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3609883Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3610346Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3610626Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3610934Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3646715Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3646973Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3647162Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3647369Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3647583Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3647974Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3648410Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3649215Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3649964Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3650540Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3650805Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3651047Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3651272Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3651517Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3651742Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3654696Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3654992Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:23:50.3655331Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0060886Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0062101Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0063070Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0064226Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0065082Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu UNKNOWN STEP 2026-12-05T08:24:25.0229840Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47497126020 -->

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

Opened 2026-12-05T10:48:07Z, updated 2026-12-05T10:48:07Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47468951443 at 2026-12-05T02:40:43Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

