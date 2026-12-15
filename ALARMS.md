# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-15T23:43:58Z. 13 open.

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

Opened 2026-11-22T21:49:57Z, updated 2026-12-15T14:41:57Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.52, examples-langgraph 1.3.3, examples-langchain-openai 1.8.10 and 9 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at fadc79fc447d: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs 30b364446a7aa3aeffd1995c318a599063e6d541 (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at 06746e6ed7e8: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/443 chore(host-intel): compute-runtime 26.44.40734.8, level-zero 1.36.0, npu-driver 1.39.1 and 1 more (`autobump/host-intel`, open since 2026-11-19T21:13:04Z): ci.yml at 0db3b50a8987: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 5bdc024d7e8f: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes fbf47346b31162478b1d27d55893c6744c3603c8 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 403971f465dc: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 4fb55e68b643: workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/462 chore(gaudi-plugin): gaudi-device-plugin 1.24.3-270 (`autobump/gaudi-plugin`, open since 2026-12-04T21:23:46Z): ci.yml at fb99c225afcb: pull_request action_required

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-15T23:43:58Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49675809897
Conclusion: **failure**, created 2026-12-15T23:38:57Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 22 lines of the failed log</summary>

```text
Surface (gaudi-vllm) canary/run.sh --surface ﻿2026-12-15T23:39:14.8682379Z ##[group]Run canary/run.sh --surface "$ID"
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8683015Z ^[[36;1mcanary/run.sh --surface "$ID"^[[0m
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8708080Z shell: /usr/bin/bash -e {0}
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8708560Z env:
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8708995Z   ID: gaudi-vllm
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8709440Z   CANARY_FREE_DISK: 1
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8709871Z   CANARY_OUT_DIR: /home/runner/work/_temp/canary-out
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:14.8710364Z ##[endgroup]
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:15.1653483Z canary gaudi-vllm: surface vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481@sha256:5d064465d751a73a729e7ecdc32c0ba5de0df1d305debb60a3d9a85b4fd3a967; cpu: INTEL(R) XEON(R) PLAT
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:15.8308675Z canary gaudi-vllm: the image's size is unreadable (see the log); pulling anyway
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:16.1340122Z canary gaudi-vllm: pull attempt 1 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:39:36.5096573Z canary gaudi-vllm: pull attempt 2 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:40:16.9856425Z canary gaudi-vllm: pull attempt 3 failed: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0@sha256:5d064465d751a73a729e7ecdc32c0ba
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:40:17.0072665Z canary gaudi-vllm: fail (hard False, exact False): pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0
Surface (gaudi-vllm) canary/run.sh --surface 2026-12-15T23:40:17.0275514Z ##[error]Process completed with exit code 1.
Report Green only when every selected engine passed ﻿2026-12-15T23:43:20.0105054Z ##[group]Run exit "${RC:-1}"
Report Green only when every selected engine passed 2026-12-15T23:43:20.0105491Z ^[[36;1mexit "${RC:-1}"^[[0m
Report Green only when every selected engine passed 2026-12-15T23:43:20.0138150Z shell: /usr/bin/bash -e {0}
Report Green only when every selected engine passed 2026-12-15T23:43:20.0138532Z env:
Report Green only when every selected engine passed 2026-12-15T23:43:20.0138815Z   RC: 1
Report Green only when every selected engine passed 2026-12-15T23:43:20.0139100Z ##[endgroup]
Report Green only when every selected engine passed 2026-12-15T23:43:20.0203711Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=49675809897 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-15T14:41:28Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/49559545177
Conclusion: **failure**, created 2026-12-15T14:10:39Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump digests, Bump cuda-test, Bump dlstreamer, Bump intel-plugins, Bump llama-cpp, Bump images, Bump npu-umd, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu, Bump k3s, PR convert-pins
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump vllm-xpu Bump 2026-12-15T14:31:50.3635689Z ##[endgroup]
Bump vllm-xpu Bump 2026-12-15T14:31:54.0260091Z hack/bump: scripts/images-lock update --only: 6d4c090c83c2bd8c5b02423c63aa4dabd41837fe641fe3b
Bump vllm-xpu Bump 2026-12-15T14:31:54.0260723Z docker.io/langfuse/langfuse:3.173.0 sha256:dd9874fb6a29aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump vllm-xpu Bump 2026-12-15T14:31:54.0261122Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump vllm-xpu Bump 2026-12-15T14:31:54.0261547Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump vllm-xpu Bump 2026-12-15T14:31:54.0262202Z images-lock: docker.io/library/busybox:1.38: the repo pins sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4 but the registry serves sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
Bump vllm-xpu Bump 2026-12-15T14:31:54.0408544Z ##[error]Process completed with exit code 1.
Bump k3s Bump ﻿2026-12-15T14:26:23.0429762Z ##[group]Run out="$RUNNER_TEMP/out"
Bump k3s Bump 2026-12-15T14:26:23.0430161Z ^[[36;1mout="$RUNNER_TEMP/out"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0430438Z ^[[36;1mmkdir -p "$out"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0430933Z ^[[36;1mcase "$REASON" in ''|known-issue:*) ;; *) echo "::error::reason must be empty or known-issue:<id>"; exit 2;; esac^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0431613Z ^[[36;1m"$RUNNER_TEMP/venv/bin/python" hack/bump "$GROUP" ${REASON:+--reason "$REASON"} \^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0432339Z ^[[36;1m  --summary "$out/summary.json" --body "$out/body.md"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0432676Z ^[[36;1mgit add -A^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0432955Z ^[[36;1mgit diff --cached --binary > "$out/bump.patch"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0433378Z ^[[36;1mki=$(jq -r '.followup // empty' "$out/summary.json")^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0433727Z ^[[36;1mif [ -n "$ki" ]; then^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0434141Z ^[[36;1m  git -c user.name=freshness -c user.email=freshness@localhost commit -qm bump^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0434777Z ^[[36;1m  "$RUNNER_TEMP/venv/bin/python" hack/bump --remove-workaround "$ki" --body "$out/followup.md"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0435440Z ^[[36;1m  git add -A^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0435735Z ^[[36;1m  git diff --cached --binary > "$out/followup.patch"^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0436057Z ^[[36;1mfi^[[0m
Bump k3s Bump 2026-12-15T14:26:23.0471343Z shell: /usr/bin/bash -e {0}
Bump k3s Bump 2026-12-15T14:26:23.0471632Z env:
Bump k3s Bump 2026-12-15T14:26:23.0471834Z   GROUP: k3s
Bump k3s Bump 2026-12-15T14:26:23.0472038Z   REASON: 
Bump k3s Bump 2026-12-15T14:26:23.0472270Z   PROMETHEUS_VERSION: 3.16.0
Bump k3s Bump 2026-12-15T14:26:23.0472695Z   PROMETHEUS_SHA256: 68727009472a2c02e1ff7f062fd5b3e637285bffc8fc2d340c76fb449d6e0f34
Bump k3s Bump 2026-12-15T14:26:23.0473155Z   KUBECONFORM_VERSION: v0.8.0
Bump k3s Bump 2026-12-15T14:26:23.0473593Z   KUBECONFORM_SHA256: 9bc2bffbf71f261128533edaf912153948b7ff238f9a531ae6d34466ec287883
Bump k3s Bump 2026-12-15T14:26:23.0474341Z   KUBECONFORM_IMAGE: ghcr.io/yannh/kubeconform:v0.8.0@sha256:faffaf43f95aa6425306e1ab8d6fcad72acb9049158f38e574c085ea1ec0f64e
Bump k3s Bump 2026-12-15T14:26:23.0474944Z   CHROME_VERSION: 157.0.8103.78
Bump k3s Bump 2026-12-15T14:26:23.0475432Z   JSONSCHEMA_VERSION: 4.26.0
Bump k3s Bump 2026-12-15T14:26:23.0475740Z   HELM4_VERSION: v4.3.1
Bump k3s Bump 2026-12-15T14:26:23.0476101Z   SHELLCHECK_VERSION: v0.11.0
Bump k3s Bump 2026-12-15T14:26:23.0476449Z   PACKAGING_VERSION: 26.3
Bump k3s Bump 2026-12-15T14:26:23.0476689Z   PYYAML_VERSION: 6.0.3
Bump k3s Bump 2026-12-15T14:26:23.0479509Z   GH_TOKEN: ***
Bump k3s Bump 2026-12-15T14:26:23.0479832Z   VLLM_RECIPES_PYTHON: /home/runner/work/_temp/venv/bin/python
Bump k3s Bump 2026-12-15T14:26:23.0480183Z ##[endgroup]
Bump k3s Bump 2026-12-15T14:26:29.5804622Z hack/bump: scripts/images-lock update --only: aa6b3070754760876b42d0e440bb34537d7196d51bc15abb0068
Bump k3s Bump 2026-12-15T14:26:29.5806004Z docker.io/langfuse/langfuse-worker:3.173.0 sha256:5e7a487540a61b2c419e869684915839b412fa46aaaf0fd43022f25f8875ba4f
Bump k3s Bump 2026-12-15T14:26:29.5806792Z docker.io/library/busybox:1.36 sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
Bump k3s Bump 2026-12-15T14:26:29.5807477Z docker.io/library/busybox:1.38 sha256:a46257e06c82ad85242d0d38077d0a52d9896389ca60a1a59d3463db586e5fa4
Bump k3s Bump 2026-12-15T14:26:29.5808596Z images-lock: docker.io/library/ubuntu:24.04: the repo pins sha256:2198e4c65076e9cb0b3d695219df667c0e3b0072da64ca3c2648aca17dcecaf5 but the registry serves sha256:168a88cc61bdd95c8f871e3903d4e0a525e340c2b28a70dadd6d1503ecc7c391
Bump k3s Bump 2026-12-15T14:26:29.5984280Z ##[error]Process completed with exit code 1.
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch ﻿2026-12-15T14:33:14.9268669Z ##[group]Run hack/bot-ci-dispatch --branch "autobump/${GROUP}"
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9268952Z ^[[36;1mhack/bot-ci-dispatch --branch "autobump/${GROUP}"^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9269161Z ^[[36;1mif [ -f .github/workflows/canary.yml ]; then^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9269411Z ^[[36;1m  hack/bot-ci-dispatch --branch "autobump/${GROUP}" --workflow canary.yml^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9269635Z ^[[36;1melse^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9269811Z ^[[36;1m  echo "no .github/workflows/canary.yml: no canary to dispatch"^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9270005Z ^[[36;1mfi^[[0m
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9297131Z shell: /usr/bin/bash -e {0}
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9297274Z env:
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9297389Z   GROUP: convert-pins
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9298688Z   GH_TOKEN: ***
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:14.9298813Z ##[endgroup]
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:54.2605955Z #458 autobump/convert-pins 4fb55e6: error: dispatched ci.yml, but no ci.yml run at 4fb55e6 is listed on autobump/convert-pins after 30 s, so the merge job reads no CI there; the next call looks again
PR convert-pins Dispatch CI (and the Canary) on the bump PR's branch 2026-12-15T14:33:54.2621340Z ##[error]Process completed with exit code 1.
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

