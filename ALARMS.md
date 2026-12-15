# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-15T23:44:20Z. 13 open.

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

