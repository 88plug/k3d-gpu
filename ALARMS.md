# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-01T05:09:08Z. 7 open.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-01T02:59:19Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.47, examples-langgraph 1.2.24, examples-langchain-openai 1.8.5 and 8 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 9f051b3722fb: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/443 chore(host-intel): compute-runtime 26.44.40734.8, level-zero 1.36.0, npu-driver 1.39.1 and 1 more (`autobump/host-intel`, open since 2026-11-19T21:13:04Z): ci.yml at 23a459e054da: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes f384eb2c0c079f7910c1c97546e9d7c55b325a11 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 3765f2abf107: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-01T02:04:10Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/46436450781
Conclusion: **failure**, created 2026-11-30T14:12:50Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-11-30T14:19:58.2346523Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-11-30T14:19:58.2346898Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-11-30T14:19:58.2378890Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-11-30T14:19:58.2379149Z env:
Report UNKNOWN STEP 2026-11-30T14:19:58.2384728Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-11-30T14:19:58.2390631Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-11-30T14:19:58.2390870Z   REF: main
Report UNKNOWN STEP 2026-11-30T14:19:58.2391049Z ##[endgroup]
Report UNKNOWN STEP 2026-11-30T14:19:58.2890098Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-11-30T14:19:58.2890560Z 
Report UNKNOWN STEP 2026-11-30T14:19:58.2890859Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-11-30T14:19:58.2891370Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-11-30T14:19:58.2892998Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-11-30T14:19:58.2895011Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2896356Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2898274Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-11-30T14:19:58.2900023Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 49s, cluster created in 9s, ready in 69s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-11-30T14:19:58.2901801Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-11-30T14:19:58.2904227Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-11-30T14:19:58.2906970Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-11-30T14:19:58.2908926Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2910098Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2911041Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2912078Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-11-30T14:19:58.2913240Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-11-30T14:19:58.2914588Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2915441Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-11-30T14:19:58.2915916Z 
Report UNKNOWN STEP 2026-11-30T14:19:58.2916292Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-11-30T14:19:58.2916733Z 
Report UNKNOWN STEP 2026-11-30T14:19:58.3072095Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-11-30T14:19:58.3072423Z with:
Report UNKNOWN STEP 2026-11-30T14:19:58.3072607Z   name: canary-result
Report UNKNOWN STEP 2026-11-30T14:19:58.3072811Z   path: canary-result.json
Report UNKNOWN STEP 2026-11-30T14:19:58.3073030Z   retention-days: 30
Report UNKNOWN STEP 2026-11-30T14:19:58.3073228Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-11-30T14:19:58.3073439Z   compression-level: 6
Report UNKNOWN STEP 2026-11-30T14:19:58.3073637Z   overwrite: false
Report UNKNOWN STEP 2026-11-30T14:19:58.3073833Z   include-hidden-files: false
Report UNKNOWN STEP 2026-11-30T14:19:58.3074240Z   archive: true
Report UNKNOWN STEP 2026-11-30T14:19:58.3074424Z ##[endgroup]
Report UNKNOWN STEP 2026-11-30T14:19:58.4174052Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-11-30T14:19:58.4194276Z Artifact name is valid!
Report UNKNOWN STEP 2026-11-30T14:19:58.4194764Z Root directory input is valid!
Report UNKNOWN STEP 2026-11-30T14:19:58.7008922Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-11-30T14:19:58.7048195Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-11-30T14:19:58.8573755Z Uploaded bytes 2321
Report UNKNOWN STEP 2026-11-30T14:19:58.8945771Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-11-30T14:19:58.8946667Z SHA256 digest of uploaded artifact is 37473e1fc53b2a7230ed318c02c35961d29635cca28db09170370482c910dcf0
Report UNKNOWN STEP 2026-11-30T14:19:58.8947280Z Finalizing artifact upload
Report UNKNOWN STEP 2026-11-30T14:19:59.3663347Z Artifact canary-result successfully finalized. Artifact ID 15389390036
Report UNKNOWN STEP 2026-11-30T14:19:59.3664351Z Artifact canary-result has been successfully uploaded! Final size is 2321 bytes. Artifact ID is 15389390036
Report UNKNOWN STEP 2026-11-30T14:19:59.3667147Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/46436450781/artifacts/15389390036
Report UNKNOWN STEP 2026-11-30T14:19:59.3791185Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-11-30T14:19:59.3791445Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-11-30T14:19:59.3820068Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-11-30T14:19:59.3820296Z env:
Report UNKNOWN STEP 2026-11-30T14:19:59.3820468Z   RC: 1
Report UNKNOWN STEP 2026-11-30T14:19:59.3820641Z ##[endgroup]
Report UNKNOWN STEP 2026-11-30T14:19:59.3876654Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=46436450781 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-01T05:09:08Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/46562583151
Conclusion: **failure**, created 2026-12-01T02:38:21Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump npu-umd, Bump intel-plugins, Bump ovms, Bump digests, Bump vllm-xpu, Bump vllm-cpu
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3849989Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3850835Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3852276Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3853242Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3853646Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3854020Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3854401Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3854819Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3855217Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:56.3855584Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.2978166Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.3525636Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.5522983Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.5677931Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.5870427Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.6308256Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.6642080Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 31.1 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.6730091Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.7944968Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:50:59.7956694Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4050182Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4300804Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4301156Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4301760Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4302320Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4303007Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4303715Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4304045Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4304310Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4304688Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4305021Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4305413Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4306069Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4306536Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4306826Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4307136Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4343543Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4343805Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4343996Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4344199Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4344410Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4344811Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4345246Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4345672Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4346408Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4346981Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4347232Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4347473Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4347690Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4347934Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4348159Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4350686Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4350978Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:00.4351600Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9161465Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9162636Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9163563Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9164604Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9165394Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-cpu UNKNOWN STEP 2026-12-01T02:51:35.9346073Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=46562583151 -->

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

Opened 2026-11-30T11:39:17Z, updated 2026-12-01T02:04:27Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/46439601474 at 2026-11-30T14:29:54Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

