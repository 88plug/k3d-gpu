# Freshness dashboard

Updated 2026-12-28 13:01 UTC by the Freshness workflow (`hack/pins report`). Every pin of class ours or eat-stock in `pins/registry.toml` against its upstream's newest stable release.

## Open alarms

blind-spot:cuda-test-image
blind-spot:dlstreamer
blind-spot:k3s
blind-spot:llama-cpp
blind-spot:npu-umd
blind-spot:ovms
bot-pr-stuck
ci-missing
red:bot-sweep.yml
red:canary.yml
red:freshness.yml
stale:bot-sweep.yml
stale:canary.yml
stale:freshness.yml
stale:watchdog.yml

## Pins behind (63)

| Group | Pin | Pinned | Latest | Type | Published | Age |
|---|---|---|---|---|---|---|
| convert-pins | `convert-pins` | `2.2.0` | `2.4.1` | minor | ? | ? |
| cuda-test | `cuda-test-image` | `13.5.0` | `13.5.1` | patch | 2026-12-09 | 18d |
| devcontainer | `dev-hadolint` | `2.15.1` | `2.18.0` | minor | 2026-12-28 | 10h |
| devcontainer | `dev-helm` | `4.3.2` | `4.3.3` | patch | 2026-12-06 | 21d |
| devcontainer | `dev-shellcheck` | `0.11.0` | `0.12.0` | minor | 2026-12-03 | 25d |
| dlstreamer | `dlstreamer` | `2026.2.0` | `2026.3.0` | minor | 2026-12-07 | 20d |
| docs-build | `docs-mkdocs-material` | `9.8.2` | `9.8.3` | patch | 2026-12-17 | 10d |
| docs-build | `docs-pymdown-extensions` | `13.1.2` | `14.0.1` | major | 2026-12-19 | 8d |
| docs-build | `image:docs-build:python:3.15.2-slim` | `3.15.2-slim` | `3.15.3-slim` | patch | 2026-12-23 | 4d |
| examples | `cert-manager` | `v1.21.3` | `v1.22.0` | minor | 2026-12-17 | 10d |
| examples | `examples-crewai` | `1.15.40` | `1.15.56` | patch | 2026-12-27 | 15h |
| examples | `examples-langchain-core` | `1.8.0` | `1.9.7` | minor | 2026-12-26 | 1d |
| examples | `examples-langchain-openai` | `1.7.4` | `1.8.11` | minor | 2026-12-17 | 10d |
| examples | `examples-langgraph` | `1.2.20` | `1.3.6` | minor | 2026-12-22 | 5d |
| examples | `examples-llama-index-core` | `0.14.25` | `0.14.26` | patch | 2026-11-13 | 44d |
| examples | `examples-llama-index-llms-openai-like` | `0.8.1` | `0.9.0` | minor | 2026-11-14 | 44d |
| examples | `examples-mcp` | `2.3.0` | `2.4.1` | minor | 2026-12-23 | 5d |
| examples | `examples-openai` | `3.49.0` | `3.76.1` | minor | 2026-12-23 | 5d |
| examples | `examples-openai-agents` | `0.24.0` | `0.30.0` | minor | 2026-12-24 | 4d |
| examples | `image:examples:ghcr.io/berriai/litellm:v1.109.1` | `v1.109.1` | `v1.115.1` | minor | ? | ? |
| examples | `image:examples:pgvector/pgvector:0.8.7-pg18-trixie` | `0.8.7-pg18-trixie` | `1.0.0-pg18-trixie` | major | 2026-12-08 | 20d |
| examples | `image:examples:redis:8.10.3` | `8.10.3` | `8.12.2` | minor | 2026-12-23 | 5d |
| flake | `nixpkgs` | `ac588ef1c914865dad517b337ea0eb9694a4021c` | `505a3d0ea1cff0c36bfe65abd7497257969d9071` | revision | 2026-12-27 | 1d |
| gaudi-plugin | `gaudi-device-plugin` | `1.24.2-481` | `1.24.3-270` | patch | 2026-12-04 | 24d |
| gguf-convert-pip | `gguf-huggingface-hub` | `2.4.0` | `2.8.0` | minor | 2026-12-17 | 11d |
| gguf-convert-pip | `gguf-tokenizers` | `0.23.3` | `1.0.1` | major | 2026-12-24 | 3d |
| gguf-convert-pip | `gguf-transformers` | `5.23.0` | `5.27.1` | minor | 2026-12-11 | 16d |
| hf-console-fallback | `hf-gemma4-26b-int4-ov` | `7b3cbc98e24a9946e561f82c752ae26cd53fc660` | `839507750c8389163331802323ab0d7d5e8a3d27` | revision | 2026-12-14 | 14d |
| hf-console-fallback | `hf-qwen3.8-27b-int4-ov` | `d15f4d91eccd11dd44f615ffdb539c61bf1f1e6e` | `52254644d633bf2b9feb93d4468f59ecb615b466` | revision | 2026-12-21 | 7d |
| host-intel | `compute-runtime` | `26.40.40196.8` | `26.44.40734.8` | minor | 2026-11-26 | 32d |
| host-intel | `level-zero` | `1.35.0` | `1.37.0` | minor | 2026-12-07 | 20d |
| host-intel | `linux-tools` | `7.3.4` | `7.4` | minor | ? | ? |
| host-intel | `npu-driver` | `1.38.0` | `1.39.1` | minor | 2026-11-19 | 38d |
| images | `image:images:ollama/ollama:0.40.16` | `0.40.16` | `0.40.26` | patch | 2026-12-24 | 3d |
| images | `ubuntu-node-base` | `26.04` | `27.04` | line | 2026-12-16 | 12d |
| intel-plugins | `intel-device-plugins` | `0.37.1` | `0.37.3` | patch | 2026-12-01 | 26d |
| k3s | `k3s` | `v1.37.2-k3s1` | `v1.37.4-k3s1` | patch | 2026-12-16 | 11d |
| llama-cpp | `llama-cpp` | `v0.9.0` | `v1.2.0` | major | 2026-12-16 | 12d |
| npu-umd | `npu-umd` | `2026.4.1` | `2026.5.1` | minor | 2026-12-09 | 18d |
| nri | `nri-balloons` | `v0.15.1` | `v0.16.0` | minor | ? | ? |
| nvctk | `nvctk` | `1.20.2-1` | `1.20.3-1` | patch | ? | ? |
| opt-in-manifests | `agent-sandbox` | `v1.0.12` | `v1.0.15` | patch | 2026-12-17 | 10d |
| opt-in-manifests | `intel-gpu-dra` | `v0.12.1` | `v0.13.0` | minor | 2026-12-23 | 4d |
| opt-in-manifests | `open-webui` | `v0.13.4` | `v0.14.3` | minor | 2026-12-18 | 9d |
| packaging-images | `image:packaging-images:ghcr.io/homebrew/brew:7.0.13` | `7.0.13` | `7.0.22` | patch | ? | ? |
| packaging-images | `image:packaging-images:goreleaser/nfpm:v2.49.0` | `v2.49.0` | `v2.49.2` | patch | 2026-12-12 | 16d |
| packaging-images | `image:packaging-images:nixos/nix:2.35.6` | `2.35.6` | `2.36.1` | minor | 2026-12-13 | 14d |
| ppa | `ppa-media` | `26.4.1-1~ppa1` | `26.4.3-1~ppa1` | patch | ? | ? |
| sglang | `sglang-xeon` | `v0.5.23` | `v1.0.0` | major | 2026-12-01 | 27d |
| telemetry | `dcgm-exporter` | `4.7.0-4.9.0` | `4.8.0-4.10.0` | minor | ? | ? |
| telemetry | `drm-exporter` | `0.3.6` | `0.3.7` | patch | ? | ? |
| telemetry | `prometheus` | `v3.16.0` | `v3.17.0` | minor | 2026-12-11 | 17d |
| telemetry | `xpumd` | `v2.4.0` | `v2.4.1` | patch | 2026-12-17 | 10d |
| tools | `ci-chrome` | `157.0.8103.78` | `159.0.8154.112` | major | ? | ? |
| tools | `ci-helm4` | `v4.3.1` | `v4.3.3` | patch | 2026-12-06 | 21d |
| tools | `ci-packaging` | `26.3` | `26.4` | minor | 2026-11-23 | 34d |
| tools | `ci-pyyaml` | `6.0.3` | `6.0.5` | patch | 2026-12-15 | 13d |
| tools | `ci-shellcheck` | `v0.11.0` | `v0.12.0` | minor | 2026-12-03 | 25d |
| tools | `helm` | `v3.22.1` | `v3.22.2` | patch | 2026-12-06 | 21d |
| tools | `kubectl` | `v1.37.2` | `v1.38.0` | minor | ? | ? |
| vllm-cpu | `vllm-cpu` | `v0.32.0` | `v0.36.0` | minor | 2026-12-25 | 3d |
| vllm-recipes | `vllm-recipes` | `294a6d27809e3b6543554214a8d99116bd7d13dd` | `570e97aac8cdbd7be65d47f7e234a5b79ed95826` | revision | ? | ? |
| vllm-xpu | `vllm-xpu` | `v0.33.0` | `v0.36.0` | minor | 2026-12-25 | 3d |

### Not resolved (4)

- `eas-release` (eat-stock): eas-release: hack/eas-release-pins failed: eas-release-pins: repos.agent-toolkit.yaml at v2.0.1 has 0 entries for intel/enterprise-inference
- `eat` (eat-stock): eat: 'v2.1.0' is not a version
- `gaudi-vllm` (gaudi-vllm): gaudi-vllm: HTTP 598 from https://vault.habana.ai/artifactory/api/storage/gaudi-docker/
- `ovms` (ovms): unconfirmed: github-release says v=2026.5.1, oci says 2026.5.0

## Open bot PRs (23)

| PR | Group | Verdict | Blocking |
|---|---|---|---|
| #466 | ppa | auto | - |
| #465 | nvctk | auto | - |
| #464 | hf-console-fallback | review | a human approval at the head |
| #463 | docs-build | review | a human approval at the head |
| #462 | gaudi-plugin | auto | - |
| #461 | devcontainer | review | a human approval at the head |
| #460 | telemetry | auto | - |
| #459 | sglang | review | a human approval at the head |
| #458 | convert-pins | auto | - |
| #457 | intel-plugins | auto | - |
| #456 | opt-in-manifests | auto | - |
| #455 | nri | auto | - |
| #454 | gguf-convert-pip | review | a human approval at the head |
| #453 | images | auto | - |
| #451 | vllm-xpu | review | a human approval at the head |
| #450 | vllm-recipes | review | a human approval at the head |
| #449 | vllm-cpu | auto | - |
| #448 | tools | review | a human approval at the head |
| #446 | packaging-images | review | a human approval at the head |
| #443 | host-intel | review | a human approval at the head |
| #441 | flake | review | a human approval at the head |
| #440 | examples | review | a human approval at the head |
| #438 | digests | review | a human approval at the head |

## EAT stock (always review)

- `eas-release`: error: eas-release: hack/eas-release-pins failed: eas-release-pins: repos.agent-toolkit.yaml at v2.0.1 has 0 entries for intel/enterprise-inference
- `eat`: error: eat: 'v2.1.0' is not a version
- `eat-litellm`: current (`v1.83.14-stable.patch.2`)
- `eat-vllm-cpu`: current (`v0.28.0`)
- `image:eat-stock:bitnamilegacy/clickhouse:25.2.1-debian-12-r0`: current (`25.2.1-debian-12-r0`)
- `image:eat-stock:bitnamilegacy/minio:2024.12.18-debian-12-r1`: current (`2024.12.18-debian-12-r1`)
- `image:eat-stock:bitnamilegacy/postgresql:17.3.0-debian-12-r1`: current (`17.3.0-debian-12-r1`)
- `image:eat-stock:bitnamilegacy/postgresql:17.5.0-debian-12-r20`: current (`17.5.0-debian-12-r20`)
- `image:eat-stock:bitnamilegacy/redis:8.0.3-debian-12-r2`: current (`8.0.3-debian-12-r2`)
- `image:eat-stock:bitnamilegacy/valkey:8.0.2-debian-12-r2`: current (`8.0.2-debian-12-r2`)
- `image:eat-stock:bitnamilegacy/zookeeper:3.9.3-debian-12-r8`: current (`3.9.3-debian-12-r8`)
- `image:eat-stock:busybox:1.36`: current (`1.36`)
- `image:eat-stock:langfuse/langfuse-worker:3.173.0`: current (`3.173.0`)
- `image:eat-stock:langfuse/langfuse:3.173.0`: current (`3.173.0`)
- `image:eat-stock:rayproject/ray:2.40.0-py312`: current (`2.40.0-py312`)
- `image:eat-stock:registry.k8s.io/agent-sandbox/python-runtime-sandbox:v0.5.0`: current (`v0.5.0`)
- `image:eat-stock:ubuntu:noble-20261024.1`: current (`noble-20261024.1`)
- `image:eat-stock:us-central1-docker.pkg.dev/k8s-staging-images/agent-sandbox/sandbox-router:latest-main`: current (`latest-main`)

## PENDING arms

A PENDING row's arm pins move only by a dated amendment pushed before it runs. Propose one with the command beside the row (a human dispatch; the PR is never bot-merged).

No PENDING row has runner paths in `pins/classes` yet.

## Known issues and stale workarounds

known-issues: 8 issue(s), 12 site(s), 10 marker(s)
report ledger H54a bench/h54/h54.py: vllm-openai-cpu 0.24.0 is inside vllm-45844's affected range <0.25.0, fixed in 0.25.0 (informational; the ledger changes only by amendment)
report ledger H53 bench/eatflow/live.sh: vllm-openai-cpu 0.24.0 is inside vllm-45844's affected range <0.25.0, fixed in 0.25.0 (informational; the ledger changes only by amendment)
report ours console/model_opt.py: vllm 0.33.0 is inside vllm-pr-51493's affected range *, no fixed release known
report ours scripts/k3d-gpu: linux-npu-driver 1.38.0 is inside linux-npu-driver-56's affected range *, no fixed release known
report ours examples/kserve/install.sh: kserve 0.21.0 is inside kserve-4592's affected range *, no fixed release known
report eat-stock integrations/eat/eat-up.sh: enterprise-agent-toolkit release-1.1.0 is inside eat-9's affected range *, no fixed release known
report eat-stock integrations/eat/gateway-values.yaml: litellm 1.83.14 is inside litellm-1.83.14-advisories's affected range <1.100.4 || >=1.101.0,<1.101.3 || >=1.102.0,<1.102.2 || >=1.103.0,<1.103.1 || >=1.104.0rc1,<1.104.0rc2, fixed in 1.100.4
report eat-stock examples/agents/litellm-gateway/requirements.txt: litellm 1.83.14 is inside litellm-1.83.14-advisories's affected range <1.100.4 || >=1.101.0,<1.101.3 || >=1.102.0,<1.102.2 || >=1.103.0,<1.103.1 || >=1.104.0rc1,<1.104.0rc2, fixed in 1.100.4
report eat-stock examples/agents/litellm-gateway/constraints.txt: litellm 1.83.14 is inside litellm-1.83.14-advisories's affected range <1.100.4 || >=1.101.0,<1.101.3 || >=1.102.0,<1.102.2 || >=1.103.0,<1.103.1 || >=1.104.0rc1,<1.104.0rc2, fixed in 1.100.4
report ours console/model_opt.py: vllm 0.33.0 is inside vllm-0.32-num-spec-tokens's affected range >=0.32.0, no fixed release known
known-issues: ok

## Ledger re-measure queue

Read-only. SUPPORTED rows of EXPERIMENTS.md whose recorded versions are a minor or major behind today's pins, or inside a known issue's affected range. A re-measure is a new pre-registered row; nothing here edits the ledger.

| # | Row | Why first | Reason | Suggested row |
|---|-----|-----------|--------|---------------|
| 1 | H57dm | ledger-rules (drives optimizer defaults) | llama.cpp b11749 -> b12110 (minor) | H57r |
| 2 | H59 | ledger-rules (drives optimizer defaults) | llama.cpp b11960 -> b12110 (minor) | H59ra |
| 3 | H6 | cited by a docs claim | rancher/k3s v1.34.1+k3s1 -> v1.37.2-k3s1 (minor) | H6r |
| 4 | H30 | cited by a docs claim | llama.cpp b11706 -> b12110 (minor) | H30r |
| 5 | H31 | cited by a docs claim | llama.cpp b11706 -> b12110 (minor) | H31r |
| 6 | H32 | cited by a docs claim | llama.cpp b11706 -> b12110 (minor) | H32r |
| 7 | H60 | cited by a docs claim | llama.cpp b11960 -> b12110 (minor) | H60r |
| 8 | H1b | other | priority-stale: vllm-openai-cpu 0.24.0 is inside vllm-45844 (<0.25.0, fixed in 0.25.0); priority-stale: vllm-openai-cpu 0.24.0 is inside vllm-50801 (<0.28.0, changed in 0.28.0); vllm-openai-cpu 0.24.0 -> 0.32.0 (minor) | H1br |

### Measured versions (SUPPORTED rows)

| Row | Measured | In the queue |
|---|---|---|
| H1b | rancher/k3s v1.37.1+k3s1; vllm-openai-cpu 0.24.0 | yes |
| H6 | openvino/model_server 2026.4.1; rancher/k3s v1.34.1+k3s1 | yes |
| H11 | cryptoandcoffee/k3d-gpu 0.1.21; rancher/k3s v1.37.1+k3s1 | no |
| H14 | rancher/k3s v1.37.1+k3s1 | no |
| H15 | rancher/k3s v1.37.1+k3s1 | no |
| H18w | cryptoandcoffee/k3d-gpu 0.1.89; rancher/k3s v1.37.1+k3s1 | no |
| H19 | cryptoandcoffee/k3d-gpu 0.1.57; openvino/model_server 2026.4.1 | no |
| H25 | cryptoandcoffee/k3d-gpu 0.1.28; openvino/model_server 2026.4.1 | no |
| H25w | cryptoandcoffee/k3d-gpu 0.1.89; hf:OpenVINO/Qwen3-4B-int4-ov b467368d; openvino/model_server 2026.4.1; rancher/k3s v1.37.1+k3s1 | no |
| H25x | cryptoandcoffee/k3d-gpu 0.1.61; hf:OpenVINO/Qwen3-4B-int4-ov b467368d; openvino/model_server 2026.4.1 | no |
| H28 | cryptoandcoffee/k3d-gpu 0.1.59; rancher/k3s v1.37.1+k3s1 | no |
| H28w | cryptoandcoffee/k3d-gpu 0.1.89; rancher/k3s v1.37.1+k3s1 | no |
| H30 | cryptoandcoffee/k3d-gpu 0.1.55; llama.cpp b11706; openvino/model_server 2026.4.1 | yes |
| H31 | cryptoandcoffee/k3d-gpu 0.1.55; llama.cpp b11706; openvino/model_server 2026.4.1 | yes |
| H32 | cryptoandcoffee/k3d-gpu 0.1.55; llama.cpp b11706; openvino/model_server 2026.4.1 | yes |
| H34 | cryptoandcoffee/k3d-gpu 0.1.55; openvino/model_server 2026.4.1 | no |
| H52w | cryptoandcoffee/k3d-gpu 0.1.89; rancher/k3s v1.37.1+k3s1 | no |
| H57dm | cryptoandcoffee/k3d-gpu 0.1.63; hf:OpenVINO/gemma-4-26b-a4b-it-int4-ov 4e5885c3; hf:google/gemma-4-26B-A4B-it-qat-q4_0-gguf d1c082be; hf:google/gemma-4-26B-A4B-it-qat-q4_0-unquantized-assistant 95371415; llama.cpp b11749; openvino/model_server 2026.4.1 | yes |
| H59 | cryptoandcoffee/k3d-gpu 0.1.83; hf:OpenVINO/gemma-4-26b-a4b-it-int4-ov 4e5885c3; hf:google/gemma-4-26B-A4B-it-qat-q4_0-gguf d1c082be; hf:google/gemma-4-26B-A4B-it-qat-q4_0-unquantized-assistant 95371415; llama.cpp b11960; openvino/model_server 2026.4.1 | yes |
| H59r | cryptoandcoffee/k3d-gpu 0.1.110; hf:OpenVINO/gemma-4-26b-a4b-it-int4-ov 4e5885c3; hf:google/gemma-4-26B-A4B-it-qat-q4_0-gguf d1c082be; hf:google/gemma-4-26B-A4B-it-qat-q4_0-unquantized-assistant 95371415; llama.cpp b12110; openvino/model_server 2026.4.1 | no |
| H60 | cryptoandcoffee/k3d-gpu 0.1.84; hf:ggml-org/Qwen3.8-Flash-Next-GGUF 91fb0035; hf:google/gemma-4-26B-A4B-it-qat-q4_0-gguf d1c082be; llama.cpp b11960 | yes |

Current pins: cryptoandcoffee/k3d-gpu 0.1.117; llama.cpp b12110; openvino/model_server 2026.4.1; rancher/k3s v1.37.2-k3s1; vllm-openai-cpu 0.32.0; vllm-openai-xpu 0.33.0

### Not machine-readable

- H16: no run section linked from the Probe column
- H18: a record block runs into the heading '### H20 pre-registration (phase-steer oracle, 2026-10-17)' (a fence left open?)
- H40: no run section linked from the Probe column

## Actions behind

GitHub Actions are pinned by commit SHA and only a human (or Dependabot) moves them: a bot token cannot push `.github/workflows/`. Apply with `git apply`, then open a PR.

```diff
--- a/.github/workflows/build-and-push.yml
+++ b/.github/workflows/build-and-push.yml
@@ -74,13 +74,13 @@
         uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1
 
       - name: Login to DockerHub
-        uses: docker/login-action@81c6f93d4bc991e510b342a00b419b3bb4efc5c6 # v4.7.0
+        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
         with:
           username: ${{ secrets.DOCKERHUB_USERNAME }}
           password: ${{ secrets.DOCKERHUB_TOKEN }}
 
       - name: Login to GitHub Container Registry
-        uses: docker/login-action@81c6f93d4bc991e510b342a00b419b3bb4efc5c6 # v4.7.0
+        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
         with:
           registry: ghcr.io
           username: ${{ github.actor }}
@@ -253,7 +253,7 @@
       # release "Latest" by default, and /releases/latest must serve the aur-v* package
       # release that packages.yml publishes.
       - name: Create GitHub Release
-        uses: softprops/action-gh-release@efb35369e0ad2afab669f228072c1b0d510eae64 # v3.0.3
+        uses: softprops/action-gh-release@4b16ca36ffa01f3b44351ceb81325d21f48602d5 # v3.1.1
         env:
           GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
         with:
--- a/.github/workflows/ci.yml
+++ b/.github/workflows/ci.yml
@@ -524,7 +524,7 @@
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
       - name: Tool versions (hack/ci-tools.env)
         run: grep -E '^[A-Z0-9_]+=' hack/ci-tools.env >> "$GITHUB_ENV"
-      - uses: azure/setup-helm@9bc31f4ebc9c6b171d7bfbaa5d006ae7abdb4310 # v5.0.1
+      - uses: azure/setup-helm@2f5e7bc67f1f9972ab16657bb795f36d8f04de0e # v5.1.0
         with:
           version: ${{ env.HELM4_VERSION }}
       - name: Install kubeconform and PyYAML
--- a/.github/workflows/docs.yml
+++ b/.github/workflows/docs.yml
@@ -81,7 +81,7 @@
           REPO: ${{ github.repository }}
           GH_TOKEN: ${{ github.token }}
         run: python3 docs-build/pages_enabled.py "$REPO"
-      - uses: actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9 # v5.0.0
+      - uses: actions/upload-pages-artifact@184611a949513b20f61dfa428290541c8711cfdf # v5.0.1
         if: steps.pages.outputs.enabled == 'true'
         with:
           path: site/
--- a/.github/workflows/freshness.yml
+++ b/.github/workflows/freshness.yml
@@ -223,7 +223,7 @@
 
       - name: Open or update the bump PR
         if: steps.s.outputs.changed == 'true'
-        uses: peter-evans/create-pull-request@5f6978faf089d4d20b00c7766989d076bb2fc7f1 # v8.1.1
+        uses: peter-evans/create-pull-request@197560e40247a4a511e4a792e6dbcfbcabd37b03 # v8.1.4
         with:
           branch: autobump/${{ matrix.group }}
           delete-branch: true
@@ -268,7 +268,7 @@
 
       - name: Open or update the workaround removal PR
         if: steps.s.outputs.changed == 'true' && steps.s.outputs.followup != ''
-        uses: peter-evans/create-pull-request@5f6978faf089d4d20b00c7766989d076bb2fc7f1 # v8.1.1
+        uses: peter-evans/create-pull-request@197560e40247a4a511e4a792e6dbcfbcabd37b03 # v8.1.4
         with:
           branch: autobump/ki-${{ steps.s.outputs.followup }}
           base: autobump/${{ matrix.group }}
@@ -440,7 +440,7 @@
         run: hack/autobump-branch-reset "autobump/amend-${ROW}"
 
       - name: Open or update the amendment PR
-        uses: peter-evans/create-pull-request@5f6978faf089d4d20b00c7766989d076bb2fc7f1 # v8.1.1
+        uses: peter-evans/create-pull-request@197560e40247a4a511e4a792e6dbcfbcabd37b03 # v8.1.4
         with:
           path: pr
           branch: autobump/amend-${{ inputs.propose_amendment }}
```

## Lag tripwire

- blind-spot:cuda-test-image: cuda-test-image is 18d behind upstream with no open PR
- blind-spot:dlstreamer: dlstreamer is 20d behind upstream with no open PR
- blind-spot:k3s: k3s is 11d behind upstream with no open PR
- blind-spot:llama-cpp: llama-cpp is 12d behind upstream with no open PR
- blind-spot:npu-umd: npu-umd is 18d behind upstream with no open PR
- blind-spot:ovms: ovms is 18d behind upstream with no open PR
