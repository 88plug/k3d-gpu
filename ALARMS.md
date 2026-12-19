# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-19T14:41:37Z. 10 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 9d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-18T22:41:40Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (9d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 12d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-19T13:27:52Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (12d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 9d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-18T22:41:47Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (9d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 9d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-18T22:41:53Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (9d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-19T13:00:56Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.5 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at d403fd548fb5: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs 048a61b1bf7f1d58f3103da0f7f4b2da8e5c261c (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at 2cf3ad6bfdef: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 9a2da0adf36cfc8005fccefccca2923801cfb6d3 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 561453ee7ed7: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 8cb8ea1ef7c3: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/463 chore(docs-build): docs-mkdocs-material 9.8.3, docs-pymdown-extensions 14.0, image:docs-build:python:3.15.2-slim 3.15.3-slim (`autobump/docs-build`, open since 2026-12-09T12:07:12Z): ci.yml at 0561d7187c8a: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-19T12:23:05Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50471221428
Conclusion: **failure**, created 2026-12-19T09:32:34Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-19T09:37:21.4761230Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-19T09:37:21.4761756Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-19T09:37:21.4799376Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-19T09:37:21.4799708Z env:
Report UNKNOWN STEP 2026-12-19T09:37:21.4806787Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-19T09:37:21.4814519Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-19T09:37:21.4814840Z   REF: main
Report UNKNOWN STEP 2026-12-19T09:37:21.4815075Z ##[endgroup]
Report UNKNOWN STEP 2026-12-19T09:37:21.5330225Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-19T09:37:21.5330609Z 
Report UNKNOWN STEP 2026-12-19T09:37:21.5330939Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-19T09:37:21.5331594Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-19T09:37:21.5333727Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-19T09:37:21.5336179Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5338017Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5340761Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-19T09:37:21.5343105Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 44s, cluster created in 10s, ready in 72s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-19T09:37:21.5345381Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-19T09:37:21.5348873Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-19T09:37:21.5352864Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-19T09:37:21.5355646Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5357207Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5358431Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5360067Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-19T09:37:21.5361755Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-19T09:37:21.5363151Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5364350Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-19T09:37:21.5365044Z 
Report UNKNOWN STEP 2026-12-19T09:37:21.5365556Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-19T09:37:21.5366200Z 
Report UNKNOWN STEP 2026-12-19T09:37:21.5485788Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-19T09:37:21.5486238Z with:
Report UNKNOWN STEP 2026-12-19T09:37:21.5486482Z   name: canary-result
Report UNKNOWN STEP 2026-12-19T09:37:21.5486760Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-19T09:37:21.5487043Z   retention-days: 30
Report UNKNOWN STEP 2026-12-19T09:37:21.5487309Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-19T09:37:21.5487576Z   compression-level: 6
Report UNKNOWN STEP 2026-12-19T09:37:21.5487839Z   overwrite: false
Report UNKNOWN STEP 2026-12-19T09:37:21.5488111Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-19T09:37:21.5488399Z   archive: true
Report UNKNOWN STEP 2026-12-19T09:37:21.5488653Z ##[endgroup]
Report UNKNOWN STEP 2026-12-19T09:37:21.6687198Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-19T09:37:21.6688606Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-19T09:37:21.6689514Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-19T09:37:21.8506782Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-19T09:37:21.8538332Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-19T09:37:21.9063981Z Uploaded bytes 2275
Report UNKNOWN STEP 2026-12-19T09:37:21.9166769Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-19T09:37:21.9167999Z SHA256 digest of uploaded artifact is 2bf7e7eb0a2a5a6d13a233a98b216fa5edfd8e39e56205d37a6ce453115a7c8e
Report UNKNOWN STEP 2026-12-19T09:37:21.9170739Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-19T09:37:22.2514044Z Artifact canary-result successfully finalized. Artifact ID 17303336680
Report UNKNOWN STEP 2026-12-19T09:37:22.2514966Z Artifact canary-result has been successfully uploaded! Final size is 2275 bytes. Artifact ID is 17303336680
Report UNKNOWN STEP 2026-12-19T09:37:22.2517818Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/50471221428/artifacts/17303336680
Report UNKNOWN STEP 2026-12-19T09:37:22.2632676Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-19T09:37:22.2632993Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-19T09:37:22.2667805Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-19T09:37:22.2668100Z env:
Report UNKNOWN STEP 2026-12-19T09:37:22.2668339Z   RC: 1
Report UNKNOWN STEP 2026-12-19T09:37:22.2668578Z ##[endgroup]
Report UNKNOWN STEP 2026-12-19T09:37:22.2729714Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50471221428 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-19T14:41:32Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50487788485
Conclusion: **failure**, created 2026-12-19T12:32:27Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump dlstreamer, Bump cuda-test, Bump images, Bump k3s, Bump npu-umd, Bump intel-plugins, Bump llama-cpp, Bump opt-in-manifests, Bump vllm-xpu, Bump vllm-cpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7347741Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7348236Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7348851Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7349322Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7349615Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7349874Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7350165Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7350437Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7350691Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:49:58.7350968Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.4329812Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.5122566Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.7698682Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.7847991Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.8032409Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.8485265Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.8829491Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 30.9 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.8901573Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.9917348Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:01.9927076Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5520135Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5677700Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5678052Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5678354Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5678824Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5679430Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5679993Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5680345Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5680670Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5681038Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5681380Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5681754Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5682675Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5683118Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5683437Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5683763Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5709616Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5709911Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5710144Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5710387Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5710702Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5711092Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5711460Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5711805Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5712695Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5713180Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5713471Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5713768Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5714002Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5714308Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5714568Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5716728Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5717007Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:02.5717305Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4677534Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4678188Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4678892Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4679538Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4680433Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-cpu UNKNOWN STEP 2026-12-19T12:50:08.4863026Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50487788485 -->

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

