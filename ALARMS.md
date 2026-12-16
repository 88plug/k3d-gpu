# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-16T01:34:59Z. 13 open.

## `blind-spot:cuda-test-image`: cuda-test-image is 5d behind upstream with no open PR

Opened 2026-12-13T05:08:45Z, updated 2026-12-15T14:40:17Z.

Pin `cuda-test-image` (group cuda-test) is at 13.5.0; upstream 13.5.1 was published 2026-12-09T19:02:56.397518Z (5d ago, limit 72 h). No autobump/cuda-test PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:dlstreamer`: dlstreamer is 8d behind upstream with no open PR

Opened 2026-12-14T15:04:48Z, updated 2026-12-15T14:40:22Z.

Pin `dlstreamer` (group dlstreamer) is at 2026.2.0; upstream 2026.3.0 was published 2026-12-07T13:20:25.343483Z (8d ago, limit 7 days). No autobump/dlstreamer PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:k3s`: k3s is 12d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-15T14:40:28Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (12d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:llama-cpp`: llama-cpp is 11d behind upstream with no open PR

Opened 2026-12-11T15:54:39Z, updated 2026-12-15T14:40:34Z.

Pin `llama-cpp` (group llama-cpp) is at v0.9.0; upstream v1.1.1 was published 2026-12-04T08:21:49Z (11d ago, limit 7 days). No autobump/llama-cpp PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `blind-spot:ovms`: ovms is 6d behind upstream with no open PR

Opened 2026-12-13T05:08:54Z, updated 2026-12-15T15:09:55Z.

Pin `ovms` (group ovms) is at 2026.4.1; upstream 2026.5.1 was published 2026-12-09T14:46:24Z (6d ago, limit 72 h). No autobump/ovms PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-15T23:44:47Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 5bdc024d7e8f: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 4fb55e68b643: workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-16T01:34:59Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49675809897
Conclusion: **failure**, created 2026-12-15T23:38:57Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-15T23:43:18.4021411Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-15T23:43:18.4022049Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-15T23:43:18.4060949Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-15T23:43:18.4061356Z env:
Report UNKNOWN STEP 2026-12-15T23:43:18.4070978Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-15T23:43:18.4081114Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-15T23:43:18.4081536Z   REF: main
Report UNKNOWN STEP 2026-12-15T23:43:18.4081820Z ##[endgroup]
Report UNKNOWN STEP 2026-12-15T23:43:18.4926769Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-15T23:43:18.4927306Z 
Report UNKNOWN STEP 2026-12-15T23:43:18.4927698Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-15T23:43:18.4928488Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-15T23:43:18.4931149Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-15T23:43:18.4934641Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 4.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4936947Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4940334Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-15T23:43:18.4943809Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 52s, cluster created in 9s, ready in 70s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-15T23:43:18.4947000Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-15T23:43:18.4951142Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-15T23:43:18.4956232Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-15T23:43:18.4959793Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4961986Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4964049Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4966160Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-15T23:43:18.4968489Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-15T23:43:18.4970406Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4972031Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-15T23:43:18.4972918Z 
Report UNKNOWN STEP 2026-12-15T23:43:18.4973805Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-15T23:43:18.4974675Z 
Report UNKNOWN STEP 2026-12-15T23:43:18.5154762Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-15T23:43:18.5155326Z with:
Report UNKNOWN STEP 2026-12-15T23:43:18.5155620Z   name: canary-result
Report UNKNOWN STEP 2026-12-15T23:43:18.5155962Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-15T23:43:18.5156300Z   retention-days: 30
Report UNKNOWN STEP 2026-12-15T23:43:18.5156631Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-15T23:43:18.5177855Z   compression-level: 6
Report UNKNOWN STEP 2026-12-15T23:43:18.5178277Z   overwrite: false
Report UNKNOWN STEP 2026-12-15T23:43:18.5178623Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-15T23:43:18.5178989Z   archive: true
Report UNKNOWN STEP 2026-12-15T23:43:18.5179300Z ##[endgroup]
Report UNKNOWN STEP 2026-12-15T23:43:18.6704339Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-15T23:43:18.6727901Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-15T23:43:18.6733925Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-15T23:43:19.0296202Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-15T23:43:19.0338007Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-15T23:43:19.3633912Z Uploaded bytes 2274
Report UNKNOWN STEP 2026-12-15T23:43:19.4455745Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-15T23:43:19.4457179Z SHA256 digest of uploaded artifact is 73cc2bfd0ae4bc5e22ff44883f8006a2d58eff051a38f37ef73afd35d0237262
Report UNKNOWN STEP 2026-12-15T23:43:19.4458473Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-15T23:43:19.9961096Z Artifact canary-result successfully finalized. Artifact ID 16944710480
Report UNKNOWN STEP 2026-12-15T23:43:19.9962596Z Artifact canary-result has been successfully uploaded! Final size is 2274 bytes. Artifact ID is 16944710480
Report UNKNOWN STEP 2026-12-15T23:43:19.9966212Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/49675809897/artifacts/16944710480
Report UNKNOWN STEP 2026-12-15T23:43:20.0105066Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-15T23:43:20.0105493Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-15T23:43:20.0138159Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-15T23:43:20.0138534Z env:
Report UNKNOWN STEP 2026-12-15T23:43:20.0138817Z   RC: 1
Report UNKNOWN STEP 2026-12-15T23:43:20.0139111Z ##[endgroup]
Report UNKNOWN STEP 2026-12-15T23:43:20.0203729Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49675809897 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-15T23:44:20Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49559545177
Conclusion: **failure**, created 2026-12-15T14:10:39Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump dlstreamer, Bump intel-plugins, Bump llama-cpp, Bump images, Bump npu-umd, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu, Bump k3s, PR convert-pins
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7222732Z 1
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7230353Z [command]/usr/bin/git rev-parse main
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7253223Z 4d2f2e7209f39de6fcb39e2883860d252f41ae06
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7263005Z [command]/usr/bin/git -c core.quotePath=false show --raw --cc --no-renames --no-abbrev --format=%H%n%T%n%P%n%G?%n%s%n%b%n###EOB### 4d2f2e7209f39de6fcb39e2883860d252f41ae06
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7296864Z [command]/usr/bin/git rev-parse autobump/convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7318701Z 4fb55e68b643aeb061bce92ec6e52599dc58637a
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7326719Z [command]/usr/bin/git log --format=%H main..autobump/convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7357052Z 4fb55e68b643aeb061bce92ec6e52599dc58637a
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7363729Z [command]/usr/bin/git -c core.quotePath=false show --raw --cc --no-renames --no-abbrev --format=%H%n%T%n%P%n%G?%n%s%n%b%n###EOB### 4fb55e68b643aeb061bce92ec6e52599dc58637a
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7396438Z [command]/usr/bin/git branch --delete --force 33d726b4-ac5e-49f3-a098-6b21003ca64a
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7428091Z Deleted branch 33d726b4-ac5e-49f3-a098-6b21003ca64a (was 4fb55e6).
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7434457Z [command]/usr/bin/git checkout --progress main --
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7748407Z Switched to branch 'main'
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7750233Z Your branch is up to date with 'origin/main'.
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7759385Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7759816Z ##[group]Pushing pull request branch to 'origin/autobump/convert-pins'
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:10.7764783Z [command]/usr/bin/git push --force-with-lease origin autobump/convert-pins:refs/heads/autobump/convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:12.4382101Z To https://github.com/88plug/k3d-gpu
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:12.4382594Z  + a14491c...4fb55e6 autobump/convert-pins -> autobump/convert-pins (forced update)
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:12.4425342Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:12.4425727Z ##[group]Create or update the pull request
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:12.4428812Z Attempting creation of pull request
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:13.0143386Z A pull request already exists for 88plug:autobump/convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:13.0143906Z Fetching existing pull request
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:13.2465646Z Attempting update of pull request
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.0811793Z Updated pull request #458 (88plug:autobump/convert-pins => main)
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.0812121Z Applying labels 'autobump,dependencies,verdict:auto'
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9001209Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9001576Z ##[group]Setting outputs
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9001768Z pull-request-branch = autobump/convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9003330Z pull-request-operation = updated
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9003780Z pull-request-head-sha = 4fb55e68b643aeb061bce92ec6e52599dc58637a
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9004217Z pull-request-number = 458
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9004529Z pull-request-url = https://github.com/88plug/k3d-gpu/pull/458
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9004935Z pull-request-commits-verified = false
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9008027Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9008387Z ##[group]Restore git configuration
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9009484Z [command]/usr/bin/git config --local --name-only --get-regexp http.https://github.com/.extraheader ^AUTHORIZATION:
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9043046Z http.https://github.com/.extraheader
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9049457Z [command]/usr/bin/git config --local --get-regexp http.https://github.com/.extraheader ^AUTHORIZATION:
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9080083Z http.https://github.com/.extraheader AUTHORIZATION: basic ***
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9082588Z [command]/usr/bin/git config --local --unset http.https://github.com/.extraheader ^AUTHORIZATION:
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9112554Z Unset config key 'http.https://github.com/.extraheader'
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9115529Z Restored checkout credential file: git-credentials-c3f534e2-6644-4f86-9691-57b3fd96cd09.config
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9118643Z [command]/usr/bin/git config --global --unset safe.directory /home/runner/work/k3d-gpu/k3d-gpu
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9146533Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9268676Z ##[group]Run hack/bot-ci-dispatch --branch "autobump/${GROUP}"
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9268953Z ^[[36;1mhack/bot-ci-dispatch --branch "autobump/${GROUP}"^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9269162Z ^[[36;1mif [ -f .github/workflows/canary.yml ]; then^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9269413Z ^[[36;1m  hack/bot-ci-dispatch --branch "autobump/${GROUP}" --workflow canary.yml^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9269637Z ^[[36;1melse^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9269812Z ^[[36;1m  echo "no .github/workflows/canary.yml: no canary to dispatch"^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9270007Z ^[[36;1mfi^[[0m
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9297135Z shell: /usr/bin/bash -e {0}
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9297275Z env:
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9297391Z   GROUP: convert-pins
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9298690Z   GH_TOKEN: ***
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:14.9298815Z ##[endgroup]
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:54.2606094Z #458 autobump/convert-pins 4fb55e6: error: dispatched ci.yml, but no ci.yml run at 4fb55e6 is listed on autobump/convert-pins after 30 s, so the merge job reads no CI there; the next call looks again
PR convert-pins UNKNOWN STEP 2026-12-15T14:33:54.2621352Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49559545177 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-15T23:43:44Z, updated 2026-12-15T23:43:44Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/49542041196 at 2026-12-15T12:39:43Z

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

Opened 2026-12-14T15:52:54Z, updated 2026-12-15T12:47:04Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/49473016895 at 2026-12-15T05:41:29Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

