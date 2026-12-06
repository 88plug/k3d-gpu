# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-06T09:29:43Z. 10 open.

## `blind-spot:k3s`: k3s is 3d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-05T21:10:12Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (3d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 5d behind upstream with no open PR

Opened 2026-12-04T08:23:37Z, updated 2026-12-05T21:10:17Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.0 was published 2026-11-30T16:57:50Z (5d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-06T08:18:29Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/443 chore(host-intel): compute-runtime 26.44.40734.8, level-zero 1.36.0, npu-driver 1.39.1 (`autobump/host-intel`, open since 2026-11-19T21:13:04Z): ci.yml at ce7ac7b346be: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): ci-chrome 158.0.8127.107, ci-helm4 v4.3.2, ci-shellcheck v0.12.0 and 3 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at f18398706919: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 13d307f09bfdf14785b75360b67955dd50993a5d (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 56154a8e81cd: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.3.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at e1b47c3982ed: pull_request action_required, workflow_dispatch in_progress

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-05T19:21:06Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47519714313
Conclusion: **failure**, created 2026-12-05T12:27:07Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-05T12:32:00.5866659Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-05T12:32:00.5867236Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-05T12:32:00.5892802Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-05T12:32:00.5893411Z env:
Report UNKNOWN STEP 2026-12-05T12:32:00.5902327Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-05T12:32:00.5912159Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-05T12:32:00.5912548Z   REF: main
Report UNKNOWN STEP 2026-12-05T12:32:00.5912828Z ##[endgroup]
Report UNKNOWN STEP 2026-12-05T12:32:00.6502581Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-05T12:32:00.6503523Z 
Report UNKNOWN STEP 2026-12-05T12:32:00.6504093Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-05T12:32:00.6505414Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-05T12:32:00.6508686Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-05T12:32:00.6511798Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6514366Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6517897Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-05T12:32:00.6521123Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 37s, cluster created in 9s, ready in 69s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-05T12:32:00.6524615Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-05T12:32:00.6530668Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-05T12:32:00.6536391Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-05T12:32:00.6540086Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6542360Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6544765Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6547009Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-05T12:32:00.6549253Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-05T12:32:00.6551058Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6552571Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-05T12:32:00.6553571Z 
Report UNKNOWN STEP 2026-12-05T12:32:00.6554223Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-05T12:32:00.6555069Z 
Report UNKNOWN STEP 2026-12-05T12:32:00.6713873Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-05T12:32:00.6714418Z with:
Report UNKNOWN STEP 2026-12-05T12:32:00.6714704Z   name: canary-result
Report UNKNOWN STEP 2026-12-05T12:32:00.6715011Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-05T12:32:00.6715334Z   retention-days: 30
Report UNKNOWN STEP 2026-12-05T12:32:00.6715642Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-05T12:32:00.6715956Z   compression-level: 6
Report UNKNOWN STEP 2026-12-05T12:32:00.6716252Z   overwrite: false
Report UNKNOWN STEP 2026-12-05T12:32:00.6716553Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-05T12:32:00.6716885Z   archive: true
Report UNKNOWN STEP 2026-12-05T12:32:00.6717168Z ##[endgroup]
Report UNKNOWN STEP 2026-12-05T12:32:00.8156438Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-05T12:32:00.8166213Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-05T12:32:00.8166995Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-05T12:32:01.1493070Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-05T12:32:01.1550955Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-05T12:32:01.4126482Z Uploaded bytes 2276
Report UNKNOWN STEP 2026-12-05T12:32:01.4760165Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-05T12:32:01.4761942Z SHA256 digest of uploaded artifact is 9c0cdc827fff14220b7fe1457da8a6603d8a767dcfee48cd47d83db762f4ceae
Report UNKNOWN STEP 2026-12-05T12:32:01.4763364Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-05T12:32:01.9735904Z Artifact canary-result successfully finalized. Artifact ID 15932289373
Report UNKNOWN STEP 2026-12-05T12:32:01.9738002Z Artifact canary-result has been successfully uploaded! Final size is 2276 bytes. Artifact ID is 15932289373
Report UNKNOWN STEP 2026-12-05T12:32:01.9739989Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/47519714313/artifacts/15932289373
Report UNKNOWN STEP 2026-12-05T12:32:01.9833496Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-05T12:32:01.9834146Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-05T12:32:01.9858536Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-05T12:32:01.9858892Z env:
Report UNKNOWN STEP 2026-12-05T12:32:01.9859283Z   RC: 1
Report UNKNOWN STEP 2026-12-05T12:32:01.9859736Z ##[endgroup]
Report UNKNOWN STEP 2026-12-05T12:32:01.9920950Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47519714313 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-06T09:29:43Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/47624756992
Conclusion: **failure**, created 2026-12-06T07:49:39Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump intel-plugins, Bump k3s, Bump images, Bump llama-cpp, Bump digests, Bump opt-in-manifests, Bump ovms, Bump npu-umd, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2125210Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2125655Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2126399Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2126966Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2127232Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2127470Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2127697Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2127944Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2128171Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:18.2128385Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.8814915Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9001108Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9393227Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9428178Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9500252Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9598967Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9669205Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 134.8 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:20.9756502Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.0963821Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.0974674Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5309651Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5547956Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5548314Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5548581Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5549077Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5549756Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5550455Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5551094Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5551378Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5551767Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5552103Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5552492Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5553168Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5553651Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5553937Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5554263Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5590511Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5590892Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5591093Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5591299Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5591515Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5591927Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5592382Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5592799Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5593590Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5594206Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5594468Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5594737Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5594967Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5595215Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5595446Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5598188Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5598498Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:21.5598857Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5702216Z hack/bump: scripts/images-lock update --only: .io/agent-sandbox/python-runtime-sandbox:v0.5.0 sha256:bbacb1409a2ec436ee8cecdfb50f626fe66eae35adbf2886df255cbf5a2b10df
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5704719Z registry.k8s.io/agent-sandbox/python-runtime-sandbox:v1.0.12 sha256:a28cf5b846f35f3391977fe6886009d1089875c1cca1ff802be3c3ff87264c47
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5707061Z registry.k8s.io/nfd/node-feature-discovery:v0.20.1 sha256:6fc5c9af9176e1acb5ce57a4a1d0c0d3eb25cd34f5bdd0efefebf0efe45a8379
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5708877Z us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main sha256:9cebf7d97f98c0ce008aec8524f23637e60b61485db18ad426897eefac156968
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5710271Z images-lock: <urlopen error [Errno -2] Name or service not known>
Bump vllm-xpu UNKNOWN STEP 2026-12-06T08:09:56.5883176Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=47624756992 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-06T09:29:13Z, updated 2026-12-06T09:29:13Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47594299409 at 2026-12-06T01:40:38Z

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

Opened 2026-12-06T08:18:06Z, updated 2026-12-06T08:18:06Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/47592164364 at 2026-12-06T01:15:49Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

