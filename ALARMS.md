# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-23T10:03:45Z. 12 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 13d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-22T23:45:50Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (13d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 15d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-22T14:50:18Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (15d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 6d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-22T23:45:56Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (6d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 13d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-22T14:50:25Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (13d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 13d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-22T14:50:29Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (13d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-23T06:45:22Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.6 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 62360e1220e9: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs d2459b10f99a84d4807eb2be29a0bb2ff2330323 (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at 251b99af1b7c: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 1e37ee6eb13ba317ed4eb742d616e912747c6ebd (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 0af41ab62931: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request failure, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 4e3a4d726360: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 8e29ca36423c: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-22T14:51:15Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51036141690
Conclusion: **failure**, created 2026-12-22T10:38:13Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-22T10:47:56.2292604Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-22T10:47:56.2292958Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-22T10:47:56.2329165Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-22T10:47:56.2329409Z env:
Report UNKNOWN STEP 2026-12-22T10:47:56.2334364Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-22T10:47:56.2339695Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-22T10:47:56.2339939Z   REF: main
Report UNKNOWN STEP 2026-12-22T10:47:56.2340105Z ##[endgroup]
Report UNKNOWN STEP 2026-12-22T10:47:56.2840518Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-22T10:47:56.2840817Z 
Report UNKNOWN STEP 2026-12-22T10:47:56.2841051Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-22T10:47:56.2841364Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-22T10:47:56.2842505Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-22T10:47:56.2843528Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2844280Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2845278Z | eat-vllm-cpu (informational) | runtime | fail | False | False | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-wor
Report UNKNOWN STEP 2026-12-22T10:47:56.2846227Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 49s, cluster created in 11s, ready in 78s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-22T10:47:56.2847334Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-22T10:47:56.2848881Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-22T10:47:56.2850447Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-22T10:47:56.2851592Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2852184Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2852888Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2853527Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-22T10:47:56.2854231Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-22T10:47:56.2854844Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2855348Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-22T10:47:56.2855631Z 
Report UNKNOWN STEP 2026-12-22T10:47:56.2855852Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-22T10:47:56.2856123Z 
Report UNKNOWN STEP 2026-12-22T10:47:56.3002673Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-22T10:47:56.3002983Z with:
Report UNKNOWN STEP 2026-12-22T10:47:56.3003152Z   name: canary-result
Report UNKNOWN STEP 2026-12-22T10:47:56.3003347Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-22T10:47:56.3003560Z   retention-days: 30
Report UNKNOWN STEP 2026-12-22T10:47:56.3003756Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-22T10:47:56.3003955Z   compression-level: 6
Report UNKNOWN STEP 2026-12-22T10:47:56.3004145Z   overwrite: false
Report UNKNOWN STEP 2026-12-22T10:47:56.3004336Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-22T10:47:56.3004536Z   archive: true
Report UNKNOWN STEP 2026-12-22T10:47:56.3004716Z ##[endgroup]
Report UNKNOWN STEP 2026-12-22T10:47:56.4087091Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-22T10:47:56.4108413Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-22T10:47:56.4129282Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-22T10:47:56.6669642Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-22T10:47:56.6695600Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-22T10:47:56.8546796Z Uploaded bytes 2302
Report UNKNOWN STEP 2026-12-22T10:47:56.9029403Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-22T10:47:56.9030161Z SHA256 digest of uploaded artifact is 03a151f4d584184032da77ea158abfedf059f49a1b1ca655a57b447b84d94d14
Report UNKNOWN STEP 2026-12-22T10:47:56.9030767Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-22T10:47:57.3546329Z Artifact canary-result successfully finalized. Artifact ID 17538885835
Report UNKNOWN STEP 2026-12-22T10:47:57.3546994Z Artifact canary-result has been successfully uploaded! Final size is 2302 bytes. Artifact ID is 17538885835
Report UNKNOWN STEP 2026-12-22T10:47:57.3549414Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/51036141690/artifacts/17538885835
Report UNKNOWN STEP 2026-12-22T10:47:57.3662631Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-22T10:47:57.3662880Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-22T10:47:57.3694997Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-22T10:47:57.3695225Z env:
Report UNKNOWN STEP 2026-12-22T10:47:57.3695398Z   RC: 1
Report UNKNOWN STEP 2026-12-22T10:47:57.3695575Z ##[endgroup]
Report UNKNOWN STEP 2026-12-22T10:47:57.3755034Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51036141690 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-23T10:03:37Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/51264116750
Conclusion: **failure**, created 2026-12-23T06:16:21Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump cuda-test, Bump digests, Bump dlstreamer, Bump npu-umd, Bump k3s, Bump intel-plugins, Bump llama-cpp, Bump opt-in-manifests, Bump images, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2874169Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2874612Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2875362Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2875926Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2876169Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2876400Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2876617Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2876852Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2877348Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:53.2877567Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:56.8998126Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:56.9375000Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:56.9871187Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:56.9946054Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.0061502Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.0252254Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.0404127Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 64.1 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.0492867Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.1771917Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.1782784Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7308122Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7529891Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7530245Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7530514Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7531002Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7531665Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7532350Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7532671Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7532936Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7533321Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7533657Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7534045Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7534702Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7535168Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7535442Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7535757Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7574266Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7574696Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7575016Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7575299Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7575536Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7575942Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7576385Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7576785Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7577781Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7578363Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7578623Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7578877Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7579108Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7579349Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7579575Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7582078Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7582377Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:34:57.7582724Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1690427Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1691674Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1692958Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1693883Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1695074Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-23T06:35:00.1863417Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=51264116750 -->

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

Opened 2026-12-23T10:03:45Z, updated 2026-12-23T10:03:45Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/51232816863 at 2026-12-23T02:56:21Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

