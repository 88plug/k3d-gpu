# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-19T08:38:13Z. 10 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 9d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-18T22:41:40Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (9d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 11d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-18T13:29:21Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (11d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 9d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-18T22:41:47Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (9d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 9d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-18T22:41:53Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (9d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-19T06:26:09Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.5 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 45c10f95992f: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/446 chore(packaging-images): image:packaging-images:goreleaser/nfpm:v2.49.0 v2.49.2, image:packaging-images:debian:trixie-slim trixie-slim, image:packaging-images:ghcr.io/homebrew/brew:7.0.13 7.0.21 and 1 more (`autobump/packaging-images`, open since 2026-11-19T21:16:13Z): ci.yml at 1489576da5e8: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 0d4966319960c6f6f29b23090ea2f1b32df93a3d (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at fa29b936fcff: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 8cb8ea1ef7c3: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at 1b3073c0f2f2: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/463 chore(docs-build): docs-mkdocs-material 9.8.3, docs-pymdown-extensions 14.0, image:docs-build:python:3.15.2-slim 3.15.3-slim (`autobump/docs-build`, open since 2026-12-09T12:07:12Z): ci.yml at 2dccae9da380: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-18T13:30:19Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50271056186
Conclusion: **failure**, created 2026-12-18T09:56:43Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-18T10:06:23.6186308Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-18T10:06:23.6187085Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-18T10:06:23.6218886Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-18T10:06:23.6219446Z env:
Report UNKNOWN STEP 2026-12-18T10:06:23.6228465Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-18T10:06:23.6239224Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-18T10:06:23.6239922Z   REF: main
Report UNKNOWN STEP 2026-12-18T10:06:23.6240448Z ##[endgroup]
Report UNKNOWN STEP 2026-12-18T10:06:23.7169289Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-18T10:06:23.7169822Z 
Report UNKNOWN STEP 2026-12-18T10:06:23.7170234Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-18T10:06:23.7171042Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-18T10:06:23.7172734Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-18T10:06:23.7174542Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.1s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7175934Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7177844Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-18T10:06:23.7180509Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 41s, cluster created in 10s, ready in 72s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-18T10:06:23.7182417Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-18T10:06:23.7184822Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-18T10:06:23.7187512Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-18T10:06:23.7189774Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7191014Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7192065Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7193308Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-18T10:06:23.7194608Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-18T10:06:23.7195710Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7196724Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-18T10:06:23.7197213Z 
Report UNKNOWN STEP 2026-12-18T10:06:23.7197725Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-18T10:06:23.7198247Z 
Report UNKNOWN STEP 2026-12-18T10:06:23.7390152Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-18T10:06:23.7390892Z with:
Report UNKNOWN STEP 2026-12-18T10:06:23.7391339Z   name: canary-result
Report UNKNOWN STEP 2026-12-18T10:06:23.7391908Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-18T10:06:23.7392468Z   retention-days: 30
Report UNKNOWN STEP 2026-12-18T10:06:23.7392948Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-18T10:06:23.7393484Z   compression-level: 6
Report UNKNOWN STEP 2026-12-18T10:06:23.7394053Z   overwrite: false
Report UNKNOWN STEP 2026-12-18T10:06:23.7394527Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-18T10:06:23.7395072Z   archive: true
Report UNKNOWN STEP 2026-12-18T10:06:23.7395568Z ##[endgroup]
Report UNKNOWN STEP 2026-12-18T10:06:23.8822353Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-18T10:06:23.8841040Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-18T10:06:23.8842119Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-18T10:06:24.2768557Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-18T10:06:24.2805231Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-18T10:06:24.6032809Z Uploaded bytes 2274
Report UNKNOWN STEP 2026-12-18T10:06:24.6825515Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-18T10:06:24.6826840Z SHA256 digest of uploaded artifact is 10a53e1958922dd26597e24e4776eb1da1e52ac1c8b4fd9b3d6ab1e8acfb1758
Report UNKNOWN STEP 2026-12-18T10:06:24.6828069Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-18T10:06:25.2267945Z Artifact canary-result successfully finalized. Artifact ID 17215698354
Report UNKNOWN STEP 2026-12-18T10:06:25.2269326Z Artifact canary-result has been successfully uploaded! Final size is 2274 bytes. Artifact ID is 17215698354
Report UNKNOWN STEP 2026-12-18T10:06:25.2271913Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/50271056186/artifacts/17215698354
Report UNKNOWN STEP 2026-12-18T10:06:25.2380309Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-18T10:06:25.2380932Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-18T10:06:25.2405327Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-18T10:06:25.2405936Z env:
Report UNKNOWN STEP 2026-12-18T10:06:25.2406392Z   RC: 1
Report UNKNOWN STEP 2026-12-18T10:06:25.2406895Z ##[endgroup]
Report UNKNOWN STEP 2026-12-18T10:06:25.2467020Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50271056186 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-19T08:38:13Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50449006126
Conclusion: **failure**, created 2026-12-19T05:28:25Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump cuda-test, Bump dlstreamer, Bump digests, Bump images, Bump k3s, Bump intel-plugins, Bump npu-umd, Bump llama-cpp, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7953414Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7954099Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7955293Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7956105Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7956547Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7956974Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7957384Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7957821Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7958246Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:01.7958645Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.7298154Z Collecting packaging==26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.7479880Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8007991Z Collecting PyYAML==6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8043736Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8115657Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8206874Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8289728Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 106.9 MB/s eta 0:00:00
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.8371756Z Installing collected packages: PyYAML, packaging
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.9546844Z 
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:05.9557486Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4690923Z v3.22.1+gd6c1a0e
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4920101Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4920485Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4920755Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4921260Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4921956Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4922712Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4923051Z ^[[36;1mgit add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4923328Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4923725Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4924082Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4924497Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4925495Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4925987Z ^[[36;1m  git add -A^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4926280Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4926604Z ^[[36;1mfi^[[0m
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4965939Z shell: /usr/bin/bash -e {0}
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4966215Z env:
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4966410Z   GROUP: vllm-xpu
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4966638Z   REASON: 
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4966859Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4967313Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4967776Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4968207Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4968947Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4969538Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4969809Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4970057Z   HELM4_VERSION: v4.3.1
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4970296Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4970554Z   PACKAGING_VERSION: 26.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4970784Z   PYYAML_VERSION: 6.0.3
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4973368Z   GH_TOKEN: ***
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4973669Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:06.4974017Z ##[endgroup]
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5706157Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5706938Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5707800Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5708576Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5709749Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu UNKNOWN STEP 2026-12-19T05:46:08.5872232Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50449006126 -->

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

