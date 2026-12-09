# Serving models locally

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*Which inference engine should serve open-weight models on your own hardware (a GB10-class box, an edge board, a Mac, a GPU server)?*

For a GPU box that serves several apps or agents at once, vLLM is the default: OpenAI-compatible, the widest model and quantisation support (NVFP4, FP8, MTP speculative decoding), tool and reasoning parsers, and the most published recipes for GB10-class boxes. llama.cpp (llama-server) is the pick for GGUF, small single-user models and edge devices such as small ARM GPU boards, and for a model that must share the GPU with ComfyUI. SGLang is the runner-up for agent-heavy prefix-sharing workloads; TGI is archived.

## Recommendation

- **Default:** vLLM: for any shared GPU server, behind a reverse proxy, apps calling a served alias
- **Runner-up:** SGLang (big-box serving) / llama.cpp (edge and single-user)
- **Switch when (most common):** Small models swapped on demand → llama.cpp + llama-swap; Mac → MLX; edge board → llama.cpp GGUF
- **Why:**
  - GB10-class decode is bandwidth-bound; vLLM's MTP speculative decoding and NVFP4/FP8 support roughly double to triple decode speed on dense models
  - vLLM also serves embeddings and rerankers, so one engine and one ops pattern covers chat and retrieval
  - llama.cpp sleeps at 0.2 GB and wakes in 2.5 s, which is the only polite way to share unified memory with ComfyUI
  - TGI is archived and TensorRT-LLM 1.4 is still an RC; neither is worth the friction on one aarch64 box
- **Choose otherwise when:**
  - Agent traffic with long shared prefixes or LoRA on NVFP4/FP8 MoE, measured faster → SGLang
  - A specific quant runs faster elsewhere on GB10 (community reports gpt-oss MXFP4 faster on SGLang/llama.cpp) → benchmark both and serve with the winner
  - Small ARM GPU edge board (Orin class) → llama.cpp or Ollama with GGUF Q4_K_M; vLLM there only via NVIDIA's edge containers
  - Several small models swapped on demand on one GPU → llama.cpp + llama-swap
  - Mac → MLX (mlx-lm) or Ollama's MLX engine
  - Datacenter fleet on Blackwell with an ops team → TensorRT-LLM / Dynamo

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **vLLM** | High-throughput inference server with PagedAttention, continuous batching, prefix caching, speculative decoding and an OpenAI-compatible API. | Apache-2.0 | self-hosted | A shared GPU server for several apps and agents; anything needing concurrency, tool calling and structured output. | One user on a small device, or the GPU is shared with other heavy jobs. |
| **SGLang** | High-throughput server with RadixAttention prefix sharing, structured generation and an OpenAI-compatible API. | Apache-2.0 | self-hosted | Agent workloads with long shared prefixes, LoRA on quantised MoE, models whose vendor recommends it. | Your recipes and parsers already work on vLLM and nothing is measured to be faster. |
| **llama.cpp (llama-server)** | C/C++ inference for GGUF models on CPU, CUDA, Metal, Vulkan; llama-server exposes an OpenAI-compatible API. | MIT | self-hosted | Single-user or edge serving, small models beside other GPU jobs, small ARM GPU boards. | Many concurrent users or agents hit one big model. |
| **Ollama** | Model manager and server wrapping llama.cpp-derived engines (and MLX on Apple Silicon) with a pull/run CLI and OpenAI-compatible API. | MIT | self-hosted | Desktops, demos and single-user devices where convenience beats control. | Production concurrency or you need server-side control of thinking and sampling. |
| **TensorRT-LLM (and NVIDIA NIM / Dynamo)** | NVIDIA's compiled-engine inference library; NIM packages it as containers, Dynamo orchestrates multi-node serving. | Apache-2.0 (NIM containers under NVIDIA AI Enterprise terms) | self-hosted | Datacenter fleets chasing the last 20 to 30% of throughput on NVIDIA hardware. | One box and a solo operator. |
| **LMDeploy** | InternLM's inference toolkit with the TurboMind engine and a PyTorch engine. | Apache-2.0 | self-hosted | InternVL vision-language models or AWQ-heavy deployments. | vLLM already serves your model well. |
| **MLX / mlx-lm (Apple Silicon)** | Apple's array framework and its LLM package with `mlx_lm.server` (OpenAI-compatible). | MIT | self-hosted | Running or fine-tuning models on a Mac. | No Apple hardware. |
| **Hugging Face TGI** | Text Generation Inference, Hugging Face's former serving stack. | Apache-2.0 | self-hosted | Nothing new. | Always for new work; migrate existing deployments to vLLM. |

## Pros and cons

- **vLLM** (Very mature, PyTorch Foundation project; v0.33.0 on 2026-11-02 (CUDA 13.0-only wheels and images from this release, PyTorch 2.14; Medusa and MLP speculators removed))
  - Pros: Broadest model-day-one support; NVFP4, FP8, MXFP4, AWQ/GPTQ; MTP and DFlash speculative decoding · Tool-call and reasoning parsers per model family, server-enforced JSON Schema (xgrammar), priority scheduling · Pooling runner serves embeddings and rerankers (`/v1/embeddings`, `/v1/rerank`, `/score`) from the same engine · Most published GB10-class recipes target vLLM (a 6B-active MoE in NVFP4 measured about 49 tok/s single stream and 163 tok/s at 8 streams)
  - Cons: Grabs a fixed GPU memory fraction; bad neighbour for ComfyUI on unified memory · Startup 2.5 to 4 minutes for big checkpoints · `--api-key` protects only `/v1` and a few prefixes; `/score`, `/rerank`, `/pooling`, `/invocations` stay open · Fast-moving flags and removed options (`guided_*` silently ignored since 0.12)
- **SGLang** (Mature, very active; v0.5.23 on 2026-11-02; SM121 (GB10) fixes since 0.5.21)
  - Pros: RadixAttention shines on tree-shaped multi-turn agent traffic with shared prefixes · Opt-in LoRA engine for FP8/NVFP4 MoE (0.5.23); some model vendors ship SGLang cookbooks first · Community reports it ahead of vLLM for gpt-oss MXFP4 on GB10
  - Cons: Fewer GB10-specific recipes; community reports NVFP4 crashes on GB10 for some models · Smaller docs surface than vLLM
- **llama.cpp (llama-server)** (Very mature, daily builds; stable tag v0.9.0 on 2026-11-04 (FP8 E4M3 quant type), build b12212 on 2026-11-09)
  - Pros: Runs anywhere: ARM boards, Mac, laptop, CPU-only, with tiny memory footprint · `--sleep-idle-seconds` and `--oom-score-adj` make it a polite neighbour beside ComfyUI (0.2 GB asleep, 2.5 s wake, measured) · `--reasoning off` disables thinking server-side; grammar-constrained output · Pairs with llama-swap to hot-swap several models behind one endpoint
  - Cons: Throughput plateaus under concurrency compared with vLLM/SGLang · GGUF conversions lag new architectures by days to weeks · Tool-call support depends on the chat template
- **Ollama** (Very popular, frequent releases; v0.40.15 on 2026-11-03)
  - Pros: Easiest install and model management; one command per model · Automatic load/unload by idle timeout; vision models out of the box · Good enough for one user on a desktop or an edge board
  - Cons: Thinking models think by default with no server-side switch, only per-request `reasoning_effort: none` · Less control over quantisation, batching and context than llama.cpp directly · Model library tags hide which exact quant you run; pin by digest
- **TensorRT-LLM (and NVIDIA NIM / Dynamo)** (Stable v1.2.1 (2026-04-20); v1.4.0 still release-candidate (rc3 on 2026-11-06, with a known NVFP4-KV issue on DSA models))
  - Pros: Peak throughput on datacenter Blackwell/Hopper when tuned · NVIDIA's own FP4 kernels
  - Cons: Build and engine-compile friction, worse on aarch64 · Slower to support new open models than vLLM/SGLang · Long RC cycles; NIM licensing for production
- **LMDeploy** (Active; v0.18.0 on 2026-09-28 (DFlash for Qwen3.5))
  - Pros: Strong 4-bit (AWQ) throughput; good for InternLM/InternVL families
  - Cons: Narrower model coverage and community outside those families
- **MLX / mlx-lm (Apple Silicon)** (Active; mlx-lm v0.32.2 on 2026-10-16)
  - Pros: Fastest path on Macs; unified memory like GB10-class boxes · LoRA fine-tuning on a laptop
  - Cons: Mac only; single-user server
- **Hugging Face TGI** (Maintenance mode since December 2025 (last release v3.3.7, 2025-12-19); repository archived (last push 2026-03-21). Hugging Face itself recommends vLLM, SGLang, llama.cpp or MLX)
  - Pros: Existing deployments keep working
  - Cons: No new architectures; archived

## Traps

- Exposing vLLM beyond loopback because `--api-key` is set: `/score`, `/rerank`, `/pooling`, `/invocations` and ops endpoints are not protected; allowlist paths at the proxy.
- Using removed request fields (`guided_json`, `guided_choice`): vLLM ignores them silently and returns schema-violating prose.
- Assuming NVFP4 is always fastest on GB10: community tests show some models faster in FP8 because SM121 lacks a native FP4 conversion instruction and falls back to Marlin; measure FP8 vs NVFP4 per model.
- Picking models by total parameters on unified memory: decode speed follows active parameters; a 6B-active MoE beats a dense 27B several-fold.
- Sizing `--max-model-len` to the model's maximum instead of p99 prompt plus output; KV memory and prefill time explode.
- Two launchers (systemd unit plus a supervisor) for one model; they fight over the container and restart the wrong model after reboot.
- Ollama thinking by default with no server switch; empty or slow answers on reasoning models.
- Temperature 0 is not deterministic under batching or speculative decoding; use seeds and repeats in evals.
- Starting new deployments on TGI (archived) or on a TensorRT-LLM release candidate.
- Floating `latest` image tags: vLLM 0.33 dropped CUDA 12.9 images; pin tags and keep the previous image until smoke tests pass.

## Sources

- [vLLM releases (v0.33.0)](https://github.com/vllm-project/vllm/releases), 2026-11-02
- [vLLM security docs](https://docs.vllm.ai/en/latest/usage/security.html), 2026-11
- [SGLang releases (v0.5.23)](https://github.com/sgl-project/sglang/releases), 2026-11-02
- [NVIDIA forum: vLLM on GB10 gpt-oss-120b MXFP4 slower than SGLang/llama.cpp](https://forums.developer.nvidia.com/t/vllm-on-gb10-gpt-oss-120b-mxfp4-slower-than-sglang-llama-cpp-what-s-missing/356651), 2026
- [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases), 2026-11-09
- [SiliconBench: LLM serving on unified-memory desktops (arXiv)](https://arxiv.org/pdf/2609.19169), 2026-09
- [Ollama releases](https://github.com/ollama/ollama/releases), 2026-11-03
- [Ollama LICENSE (MIT)](https://github.com/ollama/ollama/blob/main/LICENSE), 2026-11
- [TensorRT-LLM releases](https://github.com/NVIDIA/TensorRT-LLM/releases), 2026-11-06
- [LMDeploy releases](https://github.com/InternLM/lmdeploy/releases), 2026-09-28
- [mlx-lm releases](https://github.com/ml-explore/mlx-lm/releases), 2026-10-16
- [TGI documentation (maintenance-mode notice)](https://huggingface.co/docs/text-generation-inference/index), 2026
- [TGI repository (archived)](https://github.com/huggingface/text-generation-inference), 2026-03-21
