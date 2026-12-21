# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-21T02:10:54Z. 11 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 11d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-20T22:14:27Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (11d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 13d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-20T13:33:44Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (13d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 4d behind upstream with no open PR

Opened 2026-12-19T21:57:07Z, updated 2026-12-20T22:14:33Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.4-k3s1 was published 2026-12-16T18:11:43Z (4d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:npu-umd`: npu-umd is 11d behind upstream with no open PR

Opened 2026-12-16T21:40:24Z, updated 2026-12-20T22:14:37Z.

Pin `npu-umd` (group npu-umd) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (11d ago, limit 7 days). No autobump/npu-umd PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 11d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-20T22:14:41Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (11d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-20T22:52:42Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): cert-manager v1.22.0, examples-crewai 1.15.54, examples-langgraph 1.3.5 and 11 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at e953cff5d974: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/446 chore(packaging-images): image:packaging-images:goreleaser/nfpm:v2.49.0 v2.49.2, image:packaging-images:debian:trixie-slim trixie-slim, image:packaging-images:ghcr.io/homebrew/brew:7.0.13 7.0.21 and 1 more (`autobump/packaging-images`, open since 2026-11-19T21:16:13Z): ci.yml at 460615fe3acc: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.112, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at bc7ed897c54e: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 09eb3040f47584d46dce75dfb89ee956338a8b44 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at ada71a72ade2: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.1 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at ff01b825cb00: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-20T13:05:28Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50608739345
Conclusion: **failure**, created 2026-12-20T09:39:49Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-20T09:49:23.9496250Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-20T09:49:23.9496799Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-20T09:49:23.9533972Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-20T09:49:23.9534355Z env:
Report UNKNOWN STEP 2026-12-20T09:49:23.9541607Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-20T09:49:23.9549108Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-20T09:49:23.9549478Z   REF: main
Report UNKNOWN STEP 2026-12-20T09:49:23.9549766Z ##[endgroup]
Report UNKNOWN STEP 2026-12-20T09:49:24.0078900Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-20T09:49:24.0079451Z 
Report UNKNOWN STEP 2026-12-20T09:49:24.0079751Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-20T09:49:24.0080280Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-20T09:49:24.0081924Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-20T09:49:24.0083430Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0084550Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0086071Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-20T09:49:24.0087519Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 71s, cluster created in 11s, ready in 74s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-20T09:49:24.0089000Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-20T09:49:24.0090972Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-20T09:49:24.0093393Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-20T09:49:24.0095055Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0096076Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0096905Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0097839Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-20T09:49:24.0098848Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-20T09:49:24.0099725Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0100469Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-20T09:49:24.0100896Z 
Report UNKNOWN STEP 2026-12-20T09:49:24.0101243Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-20T09:49:24.0101739Z 
Report UNKNOWN STEP 2026-12-20T09:49:24.0298568Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-20T09:49:24.0299060Z with:
Report UNKNOWN STEP 2026-12-20T09:49:24.0299362Z   name: canary-result
Report UNKNOWN STEP 2026-12-20T09:49:24.0299695Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-20T09:49:24.0300042Z   retention-days: 30
Report UNKNOWN STEP 2026-12-20T09:49:24.0300366Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-20T09:49:24.0300702Z   compression-level: 6
Report UNKNOWN STEP 2026-12-20T09:49:24.0301018Z   overwrite: false
Report UNKNOWN STEP 2026-12-20T09:49:24.0301501Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-20T09:49:24.0301855Z   archive: true
Report UNKNOWN STEP 2026-12-20T09:49:24.0302150Z ##[endgroup]
Report UNKNOWN STEP 2026-12-20T09:49:24.1522225Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-20T09:49:24.1543237Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-20T09:49:24.1543952Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-20T09:49:24.3614626Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-20T09:49:24.3644886Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-20T09:49:24.4283558Z Uploaded bytes 2270
Report UNKNOWN STEP 2026-12-20T09:49:24.4444002Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-20T09:49:24.4444694Z SHA256 digest of uploaded artifact is fb33993727fa9f8b071e94588288426e63b926f4cabc7faa672f22a2885ba6b3
Report UNKNOWN STEP 2026-12-20T09:49:24.4445385Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-20T09:49:24.7962225Z Artifact canary-result successfully finalized. Artifact ID 17359491462
Report UNKNOWN STEP 2026-12-20T09:49:24.7963114Z Artifact canary-result has been successfully uploaded! Final size is 2270 bytes. Artifact ID is 17359491462
Report UNKNOWN STEP 2026-12-20T09:49:24.7965559Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/50608739345/artifacts/17359491462
Report UNKNOWN STEP 2026-12-20T09:49:24.8135594Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-20T09:49:24.8135937Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-20T09:49:24.8170120Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-20T09:49:24.8170410Z env:
Report UNKNOWN STEP 2026-12-20T09:49:24.8170652Z   RC: 1
Report UNKNOWN STEP 2026-12-20T09:49:24.8170886Z ##[endgroup]
Report UNKNOWN STEP 2026-12-20T09:49:24.8382926Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50608739345 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-21T02:10:54Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/50684241642
Conclusion: **failure**, created 2026-12-20T21:46:43Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump dlstreamer, Bump cuda-test, Bump digests, Bump images, Bump k3s, Bump npu-umd, Bump opt-in-manifests, Bump intel-plugins, Bump llama-cpp, Bump vllm-xpu, Bump vllm-cpu
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0129860Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0130327Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0130943Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0131604Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0131883Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0132150Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0132466Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0132740Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0132992Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:49.0133265Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:51.9573617Z Collecting packaging==26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:51.9879696Z   Downloading packaging-26.3-py3-none-any.whl.metadata (3.5 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0294782Z Collecting PyYAML==6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0381849Z   Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl.metadata (2.4 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0492239Z Downloading packaging-26.3-py3-none-any.whl (129 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0721210Z Downloading pyyaml-6.0.3-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (794 kB)
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0897624Z    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 794.2/794.2 kB 57.3 MB/s eta 0:00:00
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.0956855Z Installing collected packages: PyYAML, packaging
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.1833894Z 
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.1839914Z Successfully installed PyYAML-6.0.3 packaging-26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7612098Z v3.22.1+gd6c1a0e
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7729870Z ##[group]Run out="$RUNNER_TEMP/out"
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7730231Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7730496Z ^[[36;1mmkdir -p "$out"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7730935Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7731685Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7732218Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7732522Z ^[[36;1mgit add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7732799Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7733191Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7733500Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7733860Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7734442Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7734838Z ^[[36;1m  git add -A^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7735109Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7735395Z ^[[36;1mfi^[[0m
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7765045Z shell: /usr/bin/bash -e {0}
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7765406Z env:
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7765636Z   GROUP: vllm-cpu
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7765900Z   REASON: 
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7766157Z   PROMETHEUS_VERSION: 3.16.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7766539Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7766927Z   KUBECONFORM_VERSION: v0.8.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7767284Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7767846Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7768319Z   CHROME_VERSION: 157.0.8103.78
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7768602Z   JSONSCHEMA_VERSION: 4.26.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7768906Z   HELM4_VERSION: v4.3.1
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7769153Z   SHELLCHECK_VERSION: v0.11.0
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7769394Z   PACKAGING_VERSION: 26.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7769661Z   PYYAML_VERSION: 6.0.3
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7772001Z   GH_TOKEN: ***
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7772340Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:52.7772692Z ##[endgroup]
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7445116Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7446357Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7446926Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7447514Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7448358Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-cpu UNKNOWN STEP 2026-12-20T22:04:59.7609106Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=50684241642 -->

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

