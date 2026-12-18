# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-18T01:00:35Z. 10 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 8d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-17T22:44:17Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (8d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 10d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-17T13:54:51Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (10d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 8d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-17T22:44:24Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (8d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 8d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-17T22:44:29Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (8d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-17T22:57:50Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.52, examples-langgraph 1.3.4 and 10 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at d846e4119f9d: pull_request action_required, workflow_dispatch queued
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes e02f7d43caff3ddae184ae3e9c38ec5067b43d00 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 61f7ec71ed77: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at a3a81b5f7b08: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/460 chore(telemetry): prometheus v3.17.0, dcgm-exporter 4.8.0-4.10.0, xpumd v2.4.1 (`autobump/telemetry`, open since 2026-12-01T02:56:51Z): ci.yml at 0832a1b01be1: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/463 chore(docs-build): docs-mkdocs-material 9.8.3, docs-pymdown-extensions 14.0, image:docs-build:python:3.15.2-slim 3.15.3-slim (`autobump/docs-build`, open since 2026-12-09T12:07:12Z): ci.yml at c4922b4d0296: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-17T13:06:27Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50030065511
Conclusion: **failure**, created 2026-12-17T10:19:31Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-17T10:29:08.9833033Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-17T10:29:08.9833652Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-17T10:29:08.9872253Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-17T10:29:08.9872627Z env:
Report UNKNOWN STEP 2026-12-17T10:29:08.9882216Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-17T10:29:08.9892340Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-17T10:29:08.9892740Z   REF: main
Report UNKNOWN STEP 2026-12-17T10:29:08.9893026Z ##[endgroup]
Report UNKNOWN STEP 2026-12-17T10:29:09.0536926Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-17T10:29:09.0537343Z 
Report UNKNOWN STEP 2026-12-17T10:29:09.0537905Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-17T10:29:09.0538451Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-17T10:29:09.0540362Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-17T10:29:09.0542534Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0544162Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0546791Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-17T10:29:09.0548821Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 90s, cluster created in 9s, ready in 70s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-17T10:29:09.0550767Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-17T10:29:09.0553316Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-17T10:29:09.0556353Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-17T10:29:09.0558510Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0559746Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0560759Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0561926Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-17T10:29:09.0563206Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-17T10:29:09.0564274Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0566039Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-17T10:29:09.0567041Z 
Report UNKNOWN STEP 2026-12-17T10:29:09.0567746Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-17T10:29:09.0568621Z 
Report UNKNOWN STEP 2026-12-17T10:29:09.0725156Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-17T10:29:09.0725726Z with:
Report UNKNOWN STEP 2026-12-17T10:29:09.0726264Z   name: canary-result
Report UNKNOWN STEP 2026-12-17T10:29:09.0726619Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-17T10:29:09.0726968Z   retention-days: 30
Report UNKNOWN STEP 2026-12-17T10:29:09.0727333Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-17T10:29:09.0727678Z   compression-level: 6
Report UNKNOWN STEP 2026-12-17T10:29:09.0727995Z   overwrite: false
Report UNKNOWN STEP 2026-12-17T10:29:09.0748169Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-17T10:29:09.0748604Z   archive: true
Report UNKNOWN STEP 2026-12-17T10:29:09.0748916Z ##[endgroup]
Report UNKNOWN STEP 2026-12-17T10:29:09.2179309Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-17T10:29:09.2207167Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-17T10:29:09.2209521Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-17T10:29:09.4559582Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-17T10:29:09.4625652Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-17T10:29:09.6057364Z Uploaded bytes 2277
Report UNKNOWN STEP 2026-12-17T10:29:09.6375006Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-17T10:29:09.6376487Z SHA256 digest of uploaded artifact is c3e60ac9dab66893bc1916162f6f8ba908761e90098e0a33da4520b55d876844
Report UNKNOWN STEP 2026-12-17T10:29:09.6377628Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-17T10:29:10.0520291Z Artifact canary-result successfully finalized. Artifact ID 17105755364
Report UNKNOWN STEP 2026-12-17T10:29:10.0521723Z Artifact canary-result has been successfully uploaded! Final size is 2277 bytes. Artifact ID is 17105755364
Report UNKNOWN STEP 2026-12-17T10:29:10.0524868Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/50030065511/artifacts/17105755364
Report UNKNOWN STEP 2026-12-17T10:29:10.0649758Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-17T10:29:10.0650170Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-17T10:29:10.0682863Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-17T10:29:10.0683271Z env:
Report UNKNOWN STEP 2026-12-17T10:29:10.0683551Z   RC: 1
Report UNKNOWN STEP 2026-12-17T10:29:10.0683960Z ##[endgroup]
Report UNKNOWN STEP 2026-12-17T10:29:10.0748165Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50030065511 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-18T01:00:35Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50170849701
Conclusion: **failure**, created 2026-12-17T22:15:53Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump dlstreamer, Bump cuda-test, Bump digests, Bump images, Bump k3s, Bump intel-plugins, Bump llama-cpp, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu, Bump npu-umd
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:54.9092446Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:54.9379478Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 35.8 MB/s eta 0:00:00
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:54.9434584Z Installing collected packages: PyYAML, packaging
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.0234786Z 
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.0243585Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8528356Z v3.22.1+gd6c1a0e
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8719673Z ##[group]Run out="$RUNNER_TEMP/out"
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8719896Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8720062Z ^[[36;1mmkdir -p "$out"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8720349Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8720725Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8721185Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8721367Z ^[[36;1mgit add -A^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8721520Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8721730Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8721914Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8722128Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8722479Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8722722Z ^[[36;1m  git add -A^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8722878Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8723053Z ^[[36;1mfi^[[0m
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8752714Z shell: /usr/bin/bash -e {0}
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8752883Z env:
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8753004Z   GROUP: npu-umd
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8753148Z   REASON: 
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8753289Z   PROMETHEUS_VERSION: 3.16.0
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8753537Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8753776Z   KUBECONFORM_VERSION: v0.8.0
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8754016Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8754395Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8754694Z   CHROME_VERSION: 157.0.8103.78
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8754843Z   JSONSCHEMA_VERSION: 4.26.0
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8754983Z   HELM4_VERSION: v4.3.1
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8755111Z   SHELLCHECK_VERSION: v0.11.0
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8755249Z   PACKAGING_VERSION: 26.3
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8755377Z   PYYAML_VERSION: 6.0.3
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8757104Z   GH_TOKEN: ***
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8757262Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:55.8757522Z ##[endgroup]
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1187183Z Traceback (most recent call last):
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1190551Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 785, in <module>
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1191368Z     sys.exit(main(sys.argv))
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1191582Z              ~~~~^^^^^^^^^^
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1191860Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 757, in main
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1192276Z     out = bump(root, a.group, a.reason, a.dry_run, resolved, not a.no_tests, a.fixed_in)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1192738Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 659, in bump
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1193084Z     edits += edits_for(p, spans, cur, r)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1193321Z              ~~~~~~~~~^^^^^^^^^^^^^^^^^^
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1193760Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 140, in edits_for
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1194091Z     new = _digest_for(s, vals)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1194409Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 128, in _digest_for
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1194767Z     return oci.digest(name, tag)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1194982Z            ~~~~~~~~~~^^^^^^^^^^^
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1195296Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/pinlib/oci.py", line 103, in digest
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1195684Z     return images_lock().registry_digest(name, tag)
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1195958Z            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1196332Z   File "/home/runner/work/k3d-gpu/k3d-gpu/scripts/images-lock", line 605, in registry_digest
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1197679Z     raise ValueError("%s:%s: HTTP %d from %s" % (name, tag, e.code, url)) from None
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1198289Z ValueError: docker.io/openvino/model_server:2026.5.1-gpu: HTTP 404 from https://registry-1.docker.io/v2/openvino/model_server/manifests/2026.5.1-gpu
Bump npu-umd UNKNOWN STEP 2026-12-17T22:26:57.1395711Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50170849701 -->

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

