# Open ci-alarms

This repository has Issues disabled, so hack/ci_alarm keeps its alarms on branch `ci-status`:
alarms.json, rendered here. A new alarm, or a new text, notifies @88plug by a commit comment
on main (again every 24 h while it stays open), and the `ci-alarm` commit status on main's newest
commit is red while any alarm is open. `hack/ci_alarm ack <key>` marks one read.

Updated 2026-12-11T03:54:08Z. 9 open.

## `blind-spot:k3s`: k3s is 8d behind upstream with no open PR

Opened 2026-12-05T21:10:12Z, updated 2026-12-10T23:36:29Z.

Pin `k3s` (group k3s) is at v1.37.2-k3s1; upstream v1.37.3-k3s1 was published 2026-12-02T20:32:23Z (8d ago, limit 72 h). No autobump/k3s PR is open: the bumper is not moving it. Check the Freshness run's bump job for this group.

## `bot-pr-stuck`: bot PRs open over 72 h without green CI

Opened 2026-11-22T21:49:57Z, updated 2026-12-10T23:37:50Z.

These autobump PRs are open over 72 h and their head SHA has no successful ci.yml run:

- https://github.com/88plug/k3d-gpu/pull/440 chore(examples): examples-crewai 1.15.51, examples-langgraph 1.3.2, examples-langchain-openai 1.8.8 and 9 more (`autobump/examples`, open since 2026-11-19T21:11:34Z): ci.yml at 41deb3316295: pull_request action_required, workflow_dispatch in_progress
- https://github.com/88plug/k3d-gpu/pull/441 chore(flake): nixpkgs 1a679097240bd2402722c2ee3340320ee9b770c5 (`autobump/flake`, open since 2026-11-19T21:12:25Z): ci.yml at d0ee8f70885a: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/448 chore(tools): helm v3.22.2, ci-chrome 159.0.8154.59, ci-helm4 v4.3.3 and 4 more (`autobump/tools`, open since 2026-11-19T21:17:32Z): ci.yml at 2a4efda49371: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/449 chore(vllm-cpu): vllm-cpu v0.34.0 (`autobump/vllm-cpu`, open since 2026-11-19T21:18:03Z): ci.yml at e57476f8f846: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/450 chore(vllm-recipes): vllm-recipes 3164c37a26b82bf8fa5181f9145f063c91d6f734 (`autobump/vllm-recipes`, open since 2026-11-19T21:18:51Z): ci.yml at 18ca2fc8bf47: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/451 chore(vllm-xpu): vllm-xpu v0.34.0 (`autobump/vllm-xpu`, open since 2026-11-19T21:19:18Z): ci.yml at 969edfef1241: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/454 chore(gguf-convert-pip): gguf-transformers 5.27.0, gguf-huggingface-hub 2.7.0 (`autobump/gguf-convert-pip`, open since 2026-11-21T19:44:25Z): ci.yml at bf6dfe0699e4: pull_request action_required
- https://github.com/88plug/k3d-gpu/pull/455 chore(nri): nri-balloons v0.15.2 (`autobump/nri`, open since 2026-11-24T00:22:01Z): ci.yml at e6621bce36f7: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/457 chore(intel-plugins): intel-device-plugins 0.37.2 (`autobump/intel-plugins`, open since 2026-11-26T22:06:31Z): ci.yml at 415f86d83981: pull_request action_required, workflow_dispatch failure
- https://github.com/88plug/k3d-gpu/pull/458 chore(convert-pins): convert-pins 2.4.0 (`autobump/convert-pins`, open since 2026-12-01T02:53:06Z): ci.yml at 8d739705c8bd: pull_request action_required, workflow_dispatch failure

A PR that GITHUB_TOKEN opened or updated gets approval-held CI runs (action_required): approve them, or dispatch ci.yml on the branch.

## `ci-missing`: main's HEAD has no ci.yml run

Opened 2026-11-21T07:45:23Z, updated 2026-11-21T07:45:23Z.

main's HEAD `4d2f2e7209f39de6fcb39e2883860d252f41ae06` (committed 2026-11-21T03:24:33Z) has no ci.yml run from a push or workflow_dispatch, 2 h after the commit.

A push made with GITHUB_TOKEN starts no workflow; the watchdog dispatched ci.yml on main once when HEAD was 30 min old. Dispatch it: `gh workflow run ci.yml --ref main`.

## `red:canary.yml`: scheduled run failure

Opened 2026-11-30T14:20:27Z, updated 2026-12-10T23:36:57Z.

The latest scheduled run of `canary.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48619829210
Conclusion: **failure**, created 2026-12-10T18:44:47Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Surface (gaudi-vllm), Report
Hint: no known signature matched

<details><summary>Last 60 lines of the failed log</summary>

```text
Report UNKNOWN STEP 2026-12-10T18:49:29.3565918Z ^[[36;1m  --out canary-result.json --summary "$GITHUB_STEP_SUMMARY" --github-output "$GITHUB_OUTPUT" || rc=$?^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:29.3566709Z ^[[36;1mecho "rc=$rc" >> "$GITHUB_OUTPUT"^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:29.3597237Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-10T18:49:29.3597850Z env:
Report UNKNOWN STEP 2026-12-10T18:49:29.3606860Z   SELECTED: [{"id":"vllm-cpu","kind":"runtime","informational":false,"pinned_ref":"vllm/vllm-openai-cpu:v0.32.0@sha256:ffaba3989b9b96d95a576143c872a4110ce9800f5199b6a36eb27bdff1cbbe05"},{"id":"ovms-cpu","kind":"runtime","informational":false,"pinned_r
Report UNKNOWN STEP 2026-12-10T18:49:29.3615764Z   SHA: 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Report UNKNOWN STEP 2026-12-10T18:49:29.3616353Z   REF: main
Report UNKNOWN STEP 2026-12-10T18:49:29.3616880Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:29.4424332Z ## Canary red: gaudi-vllm
Report UNKNOWN STEP 2026-12-10T18:49:29.4425242Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4426077Z | engine | kind | verdict | hard | exact | pinned | detail |
Report UNKNOWN STEP 2026-12-10T18:49:29.4427541Z |---|---|---|---|---|---|---|
Report UNKNOWN STEP 2026-12-10T18:49:29.4430398Z | vllm-cpu | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.32.0` | surface: 30 names checked (help); 54 tool and 38 reasoning parsers console/vllm-recipes.json lists for vLLM 0.32.0 checked; 4 chat templates in /vllm-workspace/examples; text
Report UNKNOWN STEP 2026-12-10T18:49:29.4433606Z | ovms-cpu | runtime | pass | True | True | `openvino/model_server:2026.4.1-gpu` | text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 10 stream chunks, version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4435821Z | llama-cpu | runtime | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-b12110` | surface: 29 names checked (help); text ' Paris. The capital of Italy is Rome'; ready after 2.0s, 9 stream chunks, version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4438911Z | eat-vllm-cpu (informational) | runtime | pass | True | True | `vllm/vllm-openai-cpu:v0.28.0` | surface: 8 names checked (help); 48 tool and 31 reasoning parsers console/vllm-recipes.json lists for vLLM 0.28.0 checked; 4 chat templates in /vllm-works
Report UNKNOWN STEP 2026-12-10T18:49:29.4442028Z | node | node | pass | True | True | `rancher/k3s:v1.37.2-k3s1` | image built in 40s, cluster created in 11s, ready in 71s; 11 baked manifests, 11 DaemonSets, 8 pods up and steady for 20s |
Report UNKNOWN STEP 2026-12-10T18:49:29.4444930Z | vllm-xpu | surface | pass | True | True | `vllm/vllm-openai-xpu:v0.33.0` | surface: 47 names checked (static), version 0.33.0+xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_instance=s) File "/opt/venv/li
Report UNKNOWN STEP 2026-12-10T18:49:29.4449476Z | llm-scaler | surface | pass | True | True | `intel/llm-scaler-vllm:1.5` | surface: 47 names checked (static), version 0.26.1.dev0+g568afb3a1.d20260907.xpu; vllm serve --help=all did not run here (vllm serve --help=all exited 1: , kwargs), self_insta
Report UNKNOWN STEP 2026-12-10T18:49:29.4455353Z | gaudi-vllm | surface | fail | False | False | `vault.habana.ai/gaudi-docker/1.24.2/ubuntu24.04/habanalabs/vllm-0.30.0-ptupstream-2.13.0:1.24.2-481` | pull failed after 3 attempts: Error response from daemon: failed to resolve reference "vault.habana
Report UNKNOWN STEP 2026-12-10T18:49:29.4459253Z | llama-sycl | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-intel-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4461639Z | llama-vulkan | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:server-vulkan-b12110` | surface: 29 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4463275Z | llama-full | surface | pass | True | True | `ghcr.io/ggml-org/llama.cpp:full-b12110` | surface: 4 names checked (help), version 12110 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4465301Z | dlstreamer | surface | pass | True | True | `intel/dlstreamer:2026.2.0-ubuntu24` | surface: 22 names checked (gst-inspect), version 1.28.2; vapostproc registers only on a device: not checked |
Report UNKNOWN STEP 2026-12-10T18:49:29.4467779Z | sglang-xeon | surface | pass | True | True | `lmsysorg/sglang:v0.5.23-xeon` | surface: 8 names checked (help), version 0.5.23; --tp is argparse's abbreviation of --tp-size |
Report UNKNOWN STEP 2026-12-10T18:49:29.4469715Z | npu-umd | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4471583Z | ovms | surface | pass | True | True | `openvino/model_server:2026.4.1-gpu` | surface: 34 names checked (help), version 2026.4.1 |
Report UNKNOWN STEP 2026-12-10T18:49:29.4472499Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4473366Z Green means verdict pass with hard true. exact false (a golden mismatch) stays green but is not auto-merge evidence.
Report UNKNOWN STEP 2026-12-10T18:49:29.4474194Z 
Report UNKNOWN STEP 2026-12-10T18:49:29.4655395Z ##[group]Run actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9
Report UNKNOWN STEP 2026-12-10T18:49:29.4656124Z with:
Report UNKNOWN STEP 2026-12-10T18:49:29.4656602Z   name: canary-result
Report UNKNOWN STEP 2026-12-10T18:49:29.4657090Z   path: canary-result.json
Report UNKNOWN STEP 2026-12-10T18:49:29.4657614Z   retention-days: 30
Report UNKNOWN STEP 2026-12-10T18:49:29.4658538Z   if-no-files-found: warn
Report UNKNOWN STEP 2026-12-10T18:49:29.4659075Z   compression-level: 6
Report UNKNOWN STEP 2026-12-10T18:49:29.4659585Z   overwrite: false
Report UNKNOWN STEP 2026-12-10T18:49:29.4660075Z   include-hidden-files: false
Report UNKNOWN STEP 2026-12-10T18:49:29.4660541Z   archive: true
Report UNKNOWN STEP 2026-12-10T18:49:29.4661334Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:29.6102729Z With the provided path, there will be 1 file uploaded
Report UNKNOWN STEP 2026-12-10T18:49:29.6115642Z Artifact name is valid!
Report UNKNOWN STEP 2026-12-10T18:49:29.6125318Z Root directory input is valid!
Report UNKNOWN STEP 2026-12-10T18:49:29.8374364Z Uploading artifact: canary-result.zip
Report UNKNOWN STEP 2026-12-10T18:49:29.8413509Z Beginning upload of artifact content to blob storage
Report UNKNOWN STEP 2026-12-10T18:49:29.9094546Z Uploaded bytes 2267
Report UNKNOWN STEP 2026-12-10T18:49:29.9236803Z Finished uploading artifact content to blob storage!
Report UNKNOWN STEP 2026-12-10T18:49:29.9238437Z SHA256 digest of uploaded artifact is af8cc7e233a08403affef62279dcc9138d9b2de99cbd7f4b7f65c887611056e7
Report UNKNOWN STEP 2026-12-10T18:49:29.9239364Z Finalizing artifact upload
Report UNKNOWN STEP 2026-12-10T18:49:30.3047536Z Artifact canary-result successfully finalized. Artifact ID 16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3049285Z Artifact canary-result has been successfully uploaded! Final size is 2267 bytes. Artifact ID is 16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3051276Z Artifact download URL: https://github.com/88plug/k3d-gpu/actions/runs/48619829210/artifacts/16439629107
Report UNKNOWN STEP 2026-12-10T18:49:30.3173705Z ##[group]Run exit "${RC:-1}"
Report UNKNOWN STEP 2026-12-10T18:49:30.3174329Z ^[[36;1mexit "${RC:-1}"^[[0m
Report UNKNOWN STEP 2026-12-10T18:49:30.3196541Z shell: /usr/bin/bash -e {0}
Report UNKNOWN STEP 2026-12-10T18:49:30.3197110Z env:
Report UNKNOWN STEP 2026-12-10T18:49:30.3197638Z   RC: 1
Report UNKNOWN STEP 2026-12-10T18:49:30.3198107Z ##[endgroup]
Report UNKNOWN STEP 2026-12-10T18:49:30.3255997Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `canary.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48619829210 -->

## `red:freshness.yml`: scheduled run failure

Opened 2026-11-30T09:02:10Z, updated 2026-12-11T03:54:08Z.

The latest scheduled run of `freshness.yml` failed.

Run: https://github.com/88plug/k3d-gpu/actions/runs/48669464675
Conclusion: **failure**, created 2026-12-10T23:08:37Z, commit 4d2f2e7209f39de6fcb39e2883860d252f41ae06
Failed jobs: Bump cuda-test, Bump dlstreamer, Bump images, Bump npu-umd, Bump intel-plugins, Bump llama-cpp, Bump k3s, Bump opt-in-manifests, Bump vllm-cpu, Bump vllm-xpu, Bump digests
Hint: An upstream tag was re-pushed (the registry serves a new digest for a pinned tag): repin with scripts/images-lock repin, then update and check.

<details><summary>Last 60 lines of the failed log</summary>

```text
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7866656Z     ~~~~~~~~~~~~~~~^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7866878Z   File "/usr/lib/python3.14/http/client.py", line 1032, in connect
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7867310Z     self.sock = self._create_connection(
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7867519Z                 ~~~~~~~~~~~~~~~~~~~~~~~^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7867933Z         (self.host,self.port), self.timeout, self.source_address)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7868360Z         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7868816Z   File "/usr/lib/python3.14/socket.py", line 846, in create_connection
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7869210Z     for res in getaddrinfo(host, port, 0, SOCK_STREAM):
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7869466Z                ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7869732Z   File "/usr/lib/python3.14/socket.py", line 983, in getaddrinfo
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7870067Z     for res in _socket.getaddrinfo(host, port, family, type, proto, flags):
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7870383Z                ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7870681Z socket.gaierror: [Errno -2] Name or service not known
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7870867Z 
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7871008Z During handling of the above exception, another exception occurred:
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7871220Z 
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7871304Z Traceback (most recent call last):
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7871614Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 785, in <module>
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7871911Z     sys.exit(main(sys.argv))
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7872099Z              ~~~~^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7872347Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 757, in main
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7872722Z     out = bump(root, a.group, a.reason, a.dry_run, resolved, not a.no_tests, a.fixed_in)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7873094Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 667, in bump
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7873369Z     HOOK_FNS[h](root, ctx)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7873549Z     ~~~~~~~~~~~^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7873807Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/bump", line 312, in hook_repin
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7874133Z     changes = il.repin(root, files, digest_of=oci.digest)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7874468Z   File "/home/runner/work/k3d-gpu/k3d-gpu/scripts/images-lock", line 529, in repin
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7874941Z     d = resolved(m.group("ref"))
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7875241Z   File "/home/runner/work/k3d-gpu/k3d-gpu/scripts/images-lock", line 517, in resolved
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7875574Z     digests[(name, tag)] = digest_of(name, tag)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7875798Z                            ~~~~~~~~~^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7876097Z   File "/home/runner/work/k3d-gpu/k3d-gpu/hack/pinlib/oci.py", line 103, in digest
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7876423Z     return images_lock().registry_digest(name, tag)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7876663Z            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7876981Z   File "/home/runner/work/k3d-gpu/k3d-gpu/scripts/images-lock", line 597, in registry_digest
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7877307Z     with http(req) as r:
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7877478Z          ~~~~^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7877727Z   File "/home/runner/work/k3d-gpu/k3d-gpu/scripts/images-lock", line 577, in http
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7878051Z     return urllib.request.urlopen(req, timeout=60)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7878278Z            ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7878545Z   File "/usr/lib/python3.14/urllib/request.py", line 187, in urlopen
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7878823Z     return opener.open(url, data, timeout)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7879037Z            ~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7879296Z   File "/usr/lib/python3.14/urllib/request.py", line 487, in open
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7879817Z     response = self._open(req, data)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7880070Z   File "/usr/lib/python3.14/urllib/request.py", line 504, in _open
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7880385Z     result = self._call_chain(self.handle_open, protocol, protocol +
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7880649Z                               '_open', req)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7880921Z   File "/usr/lib/python3.14/urllib/request.py", line 464, in _call_chain
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7881198Z     result = func(*args)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7881540Z   File "/usr/lib/python3.14/urllib/request.py", line 1369, in https_open
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7881863Z     return self.do_open(http.client.HTTPSConnection, req,
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7882130Z            ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7882359Z                         context=self._context)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7882573Z                         ^^^^^^^^^^^^^^^^^^^^^^
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7882834Z   File "/usr/lib/python3.14/urllib/request.py", line 1324, in do_open
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7883110Z     raise URLError(err)
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.7883383Z urllib.error.URLError: <urlopen error [Errno -2] Name or service not known>
Bump digests UNKNOWN STEP 2026-12-10T23:14:51.8049945Z ##[error]Process completed with exit code 1.
```
</details>

Re-dispatched `freshness.yml` on main once after this run; a further re-dispatch happens only after a new failed scheduled run.
<!-- watchdog:dispatched=48669464675 -->

## `stale:bot-sweep.yml`: no successful scheduled run within 7 h

Opened 2026-12-11T03:53:38Z, updated 2026-12-11T03:53:38Z.

`bot-sweep.yml` (cron `13 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48612266435 at 2026-12-10T18:06:39Z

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

Opened 2026-12-10T09:59:15Z, updated 2026-12-10T18:14:15Z.

`watchdog.yml` (cron `47 * * * *`, every 1 h) has no successful scheduled run within 7 h (period + 6 h).

Last successful scheduled run: https://github.com/88plug/k3d-gpu/actions/runs/48520107532 at 2026-12-10T09:58:32Z

A scheduled run that never starts leaves no red run: check the workflow is enabled and that its last runs were not skipped.

