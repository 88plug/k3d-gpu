# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-09T21:45:09Z. 11 open.

## `blind-spot:k3s`: k3s is 6d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-09T12:12:46Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (6d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 8d behind upstream with no open PR

Opened 2026-12-08T02:49:20Z, updated 2026-12-08T19:17:38Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (8d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 8d behind upstream with no open PR

Opened 2026-12-04T08:23:37Z, updated 2026-12-08T19:17:44Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (8d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-09T17:22:30Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 501b0eeec880: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.3.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 7ec613b8f515: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-09T21:45:09Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48358524824
Conclusion: **failure**, created 2026-12-09T17:11:24Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-09T17:20:56.2239995Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-09T17:20:56.2240502Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-09T17:20:56.2275151Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-09T17:20:56.2275481Z env:
Report UNKNOWN STEP 2026-12-09T17:20:56.2282899Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-09T17:20:56.2290582Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-09T17:20:56.2290913Z   REF: main
Report UNKNOWN STEP 2026-12-09T17:20:56.2291162Z ##[endgroup]
Report UNKNOWN STEP 2026-12-09T17:20:56.2836476Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-09T17:20:56.2836781Z 
Report UNKNOWN STEP 2026-12-09T17:20:56.2837068Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-09T17:20:56.2837479Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-09T17:20:56.2839004Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-09T17:20:56.2840464Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2841722Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2843270Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-09T17:20:56.2844667Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 41s, cluster created in 9s, ready in 70s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-09T17:20:56.2846099Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-09T17:20:56.2847969Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-09T17:20:56.2850169Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-09T17:20:56.2851892Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2852851Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2853615Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2854486Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-09T17:20:56.2855457Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-09T17:20:56.2856261Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2856957Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-09T17:20:56.2857350Z 
Report UNKNOWN STEP 2026-12-09T17:20:56.2857670Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-09T17:20:56.2858046Z 
Report UNKNOWN STEP 2026-12-09T17:20:56.3001695Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-09T17:20:56.3002136Z with:
Report UNKNOWN STEP 2026-12-09T17:20:56.3002390Z   name: canary-result
Report UNKNOWN STEP 2026-12-09T17:20:56.3002669Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-09T17:20:56.3002954Z   retention-days: 30
Report UNKNOWN STEP 2026-12-09T17:20:56.3003225Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-09T17:20:56.3020754Z   compression-level: 6
Report UNKNOWN STEP 2026-12-09T17:20:56.3021044Z   overwrite: false
Report UNKNOWN STEP 2026-12-09T17:20:56.3021325Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-09T17:20:56.3021739Z   archive: true
Report UNKNOWN STEP 2026-12-09T17:20:56.3021991Z ##[endgroup]
Report UNKNOWN STEP 2026-12-09T17:20:56.4163129Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-09T17:20:56.4175843Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-09T17:20:56.4183884Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-09T17:20:56.7212493Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-09T17:20:56.7242720Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-09T17:20:56.9156686Z Uploaded bytes 2271
Report UNKNOWN STEP 2026-12-09T17:20:56.9639930Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-09T17:20:56.9640806Z SHA256 digest of uploaded artifact is 2607e67b1819e4c83e1a966a14a509ec24e46a67b18b9d4f4c2d597d612abdfd
Report UNKNOWN STEP 2026-12-09T17:20:56.9641456Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-09T17:20:57.3914958Z Artifact canary-result successfully finalized. Artifact ID 16312038918
Report UNKNOWN STEP 2026-12-09T17:20:57.3915812Z Artifact canary-result has been successfully uploaded! Final size is 2271 bytes. Artifact ID is 16312038918
Report UNKNOWN STEP 2026-12-09T17:20:57.3918255Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/48358524824/artifacts/16312038918
Report UNKNOWN STEP 2026-12-09T17:20:57.4030898Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-09T17:20:57.4031226Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-09T17:20:57.4060038Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-09T17:20:57.4060337Z env:
Report UNKNOWN STEP 2026-12-09T17:20:57.4060582Z   RC: 1
Report UNKNOWN STEP 2026-12-09T17:20:57.4060835Z ##[endgroup]
Report UNKNOWN STEP 2026-12-09T17:20:57.4115415Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48358524824 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-09T17:21:54Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48294099249
Conclusion: **failure**, created 2026-12-09T11:42:24Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump dlstreamer, Bump intel-plugins, Bump images, Bump k3s, Bump llama-cpp, Bump npu-umd, Bump ovms, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3055188Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3055788Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3056730Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3057409Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3057797Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3058165Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3058539Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3058925Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3059313Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:19.3059667Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.5734490Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.6231550Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.6724049Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.6855434Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.7017155Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.7389461Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.7703322Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 31.6 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.7773404Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.8950970Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:21.8959850Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4219950Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4503007Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4503318Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4503549Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4503982Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4504550Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4505181Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4505473Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4505710Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4506022Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4506530Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4506845Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4507381Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4507765Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4508002Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4508266Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4541385Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4541624Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4541803Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4542017Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4542216Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4542584Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4542945Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4543291Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4543880Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4544342Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4544563Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4544776Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4544973Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4545195Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4545393Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4547906Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4548171Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:04:22.4548464Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0564154Z hack/bump: scripts/images-lock update --only: andbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0565827Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0567258Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0568674Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0569794Z images-lock: <urlopen error [Errno -3] Temporary failure in name resolution>
Bump vllm-xpu UNKNOWN STEP 2026-12-09T12:05:50.0733483Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48294099249 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-09T21:44:53Z, updated 2026-12-09T21:44:53Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48289920275 at 2026-12-09T11:17:46Z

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

Opened 2026-12-09T17:22:00Z, updated 2026-12-09T17:22:00Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48241678353 at 2026-12-09T06:10:45Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

