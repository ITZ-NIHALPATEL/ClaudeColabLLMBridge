# Claude Colab LLM Bridge

### Run LLMs for Free on Google Colab — Drop-in Backend for Claude Code, Continue, and Any OpenAI-Compatible Client

> **Offload all LLM inference to Google Colab's free T4 GPU (15 GB VRAM). Your local machine stays cool — zero local compute, zero cost.**

[![LM Studio](https://img.shields.io/badge/LM_Studio-Open_In_Colab-6B48FF?labelColor=2D2A4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_LM_Studio_Bridge.ipynb)
[![Ollama](https://img.shields.io/badge/Ollama-Open_In_Colab-FF4B4B?labelColor=4A2A2A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_Ollama_Bridge.ipynb)
[![vLLM](https://img.shields.io/badge/vLLM-Open_In_Colab-0096FF?labelColor=2A3D4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_vLLM_Sglang_Bridge.ipynb)

<!-- Badges -->

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/ITZ-NIHALPATEL/ClaudeColabLLMBridge?style=social)](https://github.com/ITZ-NIHALPATEL/ClaudeColabLLMBridge/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ITZ-NIHALPATEL/ClaudeColabLLMBridge?style=social)](https://github.com/ITZ-NIHALPATEL/ClaudeColabLLMBridge/network/members)
[![GitHub issues](https://img.shields.io/github/issues/ITZ-NIHALPATEL/ClaudeColabLLMBridge)](https://github.com/ITZ-NIHALPATEL/ClaudeColabLLMBridge/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/ITZ-NIHALPATEL/ClaudeColabLLMBridge)](https://github.com/ITZ-NIHALPATEL/ClaudeColabLLMBridge/commits/main)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-orange?logo=jupyter)](https://jupyter.org/)

---

## Why This Exists

Running large language models locally through tools like LM Studio, Ollama, or vLLM demands significant system resources — CPU, RAM, and GPU VRAM. On most consumer laptops, this causes thermal throttling, high fan noise, and makes multitasking painful.

**Claude Colab LLM Bridge** solves this by offloading **all LLM inference** to a **free Google Colab T4 GPU** (15 GB VRAM). Your local machine only runs the lightweight Claude Code CLI or VS Code extension while the heavy model inference happens in the cloud — completely free. No API keys, no subscriptions, no local GPU required.

## Choose Your Backend

This project provides **3 ready-to-use notebooks**, each using a different inference engine. Choose the one that fits your workflow:

| Feature                    | 🔧 LM Studio                                                                                                                                                                                 | 🦙 Ollama                                                                                                                                                                                 | ⚡ vLLM                                                                                                                                                                                        |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **One-Click Launch** | [![LM Studio](https://img.shields.io/badge/LM_Studio-Open_In_Colab-6B48FF?labelColor=2D2A4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_LM_Studio_Bridge.ipynb) | [![Ollama](https://img.shields.io/badge/Ollama-Open_In_Colab-FF4B4B?labelColor=4A2A2A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_Ollama_Bridge.ipynb) | [![vLLM](https://img.shields.io/badge/vLLM-Open_In_Colab-0096FF?labelColor=2A3D4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_vLLM_Sglang_Bridge.ipynb) |
| **Model Format**     | GGUF (quantized)                                                                                                                                                                             | Ollama Library                                                                                                                                                                            | SafeTensors (FP16/BF16)                                                                                                                                                                        |
| **Model Source**     | Hugging Face                                                                                                                                                                                 | Ollama Registry                                                                                                                                                                           | Hugging Face                                                                                                                                                                                   |
| **Quantization**     | Interactive picker (Q4_K_M, Q5_K_M, Q8_0, etc.)                                                                                                                                              | Automatic (Ollama default)                                                                                                                                                                | None (full precision)                                                                                                                                                                          |
| **API Proxy**        | Direct (native OpenAI API)                                                                                                                                                                   | LiteLLM (Anthropic → OpenAI)                                                                                                                                                             | LiteLLM (Anthropic → OpenAI)                                                                                                                                                                  |
| **Tunnel**           | Cloudflare Quick Tunnel                                                                                                                                                                      | Pinggy                                                                                                                                                                                    | Pinggy                                                                                                                                                                                         |
| **TPU Support**      | ❌                                                                                                                                                                                           | ❌                                                                                                                                                                                        | ✅ (TPU v2)                                                                                                                                                                                    |
| **Best For**         | Maximum VRAM efficiency, large quantized models                                                                                                                                              | Simplicity, quick setup, Ollama ecosystem                                                                                                                                                 | Maximum throughput, unquantized models, tool calling                                                                                                                                           |

## Architecture

### LM Studio Backend

```
+-----------------------+       Cloudflare Tunnel        +-----------------------------+
|   Your Local Machine  | <=============================> |     Google Colab (T4 GPU)   |
|                       |       (HTTPS, secure)          |                             |
|  Claude Code CLI      |                                |  LM Studio Headless (lms)   |
|  Continue (VS Code)   |  trycloudflare.com endpoint    |  GGUF Model in GPU VRAM     |
|  Any OpenAI Client    |                                |  OpenAI-compatible API:1234 |
+-----------------------+                                +-----------------------------+
```

### Ollama Backend

```
+-----------------------+         Pinggy Tunnel          +-----------------------------+
|   Your Local Machine  | <=============================> |     Google Colab (T4 GPU)   |
|                       |       (HTTPS, secure)          |                             |
|  Claude Code CLI      |                                |  Ollama Server (:11434)     |
|  Continue (VS Code)   |  pinggy.net endpoint           |  LiteLLM Proxy (:8001)      |
|  Any OpenAI Client    |                                |  Model in GPU VRAM          |
+-----------------------+                                +-----------------------------+
```

### vLLM Backend

```
+-----------------------+         Pinggy Tunnel          +-----------------------------+
|   Your Local Machine  | <=============================> |  Google Colab (T4 GPU/TPU)  |
|                       |       (HTTPS, secure)          |                             |
|  Claude Code CLI      |                                |  vLLM Engine (:8000)        |
|  Continue (VS Code)   |  pinggy.net endpoint           |  LiteLLM Proxy (:8001)      |
|  Any OpenAI Client    |                                |  PagedAttention + CUDA      |
+-----------------------+                                +-----------------------------+
```

## Features

- **Zero Local GPU Usage** — All LLM inference runs on Google Colab's free T4 GPU (15 GB VRAM). Your local machine stays cool and responsive.
- **3 Inference Backends** — Choose between LM Studio (GGUF), Ollama, or vLLM depending on your model format and performance needs.
- **Secure HTTPS Tunnels** — Exposes the Colab API server over HTTPS using Cloudflare Quick Tunnels or Pinggy. No accounts, no port forwarding, no ngrok tokens.
- **OpenAI-Compatible API** — All backends expose the standard `/v1/chat/completions` endpoint. Works with any tool that supports the OpenAI Chat Completions API.
- **Claude Code Native** — Acts as a drop-in backend for Claude Code by setting `ANTHROPIC_BASE_URL` in `.claude/settings.json`.
- **Continue (VS Code) Compatible** — Works with the Continue VS Code extension via `config.yaml`.
- **Interactive Model Selection** — LM Studio bridge dynamically fetches all `.gguf` quantization files and lets you choose. Ollama and vLLM use registry/repo-based selection.
- **Smart Download with Progress Bar** — All backends show real-time download progress with automatic cache detection to skip re-downloads.
- **Full GPU Offloading** — Forces maximum GPU VRAM utilization across all backends. No silent CPU fallback.
- **Polished Error Handling** — Styled HTML error widgets with troubleshooting steps instead of raw Python stack traces.
- **XSS-Safe Output** — All user-facing HTML is sanitized with `html.escape()` to prevent cross-site scripting.
- **TPU Support** — The vLLM backend supports Google Colab's TPU v2 runtime for models that benefit from tensor parallelism.

## Supported Models

### LM Studio (GGUF Quantized)

Any GGUF model on Hugging Face that fits within 15 GB VRAM:

| Model                                | Recommended Quant | VRAM    |
| ------------------------------------ | ----------------- | ------- |
| `unsloth/Qwen3-8B-GGUF`            | Q4_K_M            | ~5.5 GB |
| `bartowski/gemma-3-12b-it-GGUF`    | Q4_K_M            | ~8 GB   |
| `unsloth/Phi-4-mini-instruct-GGUF` | Q4_K_M            | ~3 GB   |
| `ruv/ruvltra-claude-code`          | Q4_K_M            | ~5 GB   |

### Ollama

Any model from the [Ollama Library](https://ollama.com/library):

| Model               | Command                         | VRAM   |
| ------------------- | ------------------------------- | ------ |
| `qwen3:8b`        | `ollama pull qwen3:8b`        | ~5 GB  |
| `gemma3:12b`      | `ollama pull gemma3:12b`      | ~8 GB  |
| `llama3.1:8b`     | `ollama pull llama3.1:8b`     | ~5 GB  |
| `devstral:latest` | `ollama pull devstral:latest` | ~14 GB |

### vLLM (FP16 SafeTensors)

Any standard Hugging Face model (≤ 3B at FP16 for free T4):

| Model                        | Format      | VRAM  |
| ---------------------------- | ----------- | ----- |
| `WeiboAI/VibeThinker-3B`   | SafeTensors | ~6 GB |
| `Qwen/Qwen2.5-3B-Instruct` | SafeTensors | ~6 GB |
| `microsoft/phi-2`          | SafeTensors | ~5 GB |

> [!TIP]
> **LM Studio:** Use Q4_K_M or Q5_K_M for the best quality/VRAM balance. Q8_0+ may exceed T4 memory for 8B+ models.
> **Ollama:** Models auto-quantize. Use `:latest` tags for recommended quantization.
> **vLLM:** Stick to ≤ 3B parameter models at FP16 on the free T4. Use `GPU_UTILIZATION=0.90` to prevent OOM.

## Quick Start

### Option A: LM Studio Backend (GGUF Models)

1. **Open the notebook:** [![LM Studio](https://img.shields.io/badge/LM_Studio-Open_In_Colab-6B48FF?labelColor=2D2A4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_LM_Studio_Bridge.ipynb)
2. Set **Runtime > Change runtime type > T4 GPU**.
3. Set `REPO_ID` to a Hugging Face GGUF repo (e.g., `unsloth/Qwen3-8B-GGUF`).
4. Click **Runtime > Run all** (`Ctrl+F9`).
5. Select your quantization when prompted.
6. Copy the `trycloudflare.com` URL and paste it into your local config.

### Option B: Ollama Backend

1. **Open the notebook:** [![Ollama](https://img.shields.io/badge/Ollama-Open_In_Colab-FF4B4B?labelColor=4A2A2A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_Ollama_Bridge.ipynb)
2. Set **Runtime > Change runtime type > T4 GPU**.
3. Set `MODEL_NAME` to an Ollama model (e.g., `qwen3:8b`).
4. Click **Runtime > Run all** (`Ctrl+F9`).
5. Copy the `pinggy.net` URL and paste it into your local config.

### Option C: vLLM Backend (High Performance)

1. **Open the notebook:** [![vLLM](https://img.shields.io/badge/vLLM-Open_In_Colab-0096FF?labelColor=2A3D4A&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/ITZ-NIHALPATEL/ClaudeColabLLMBridge/blob/main/Colab_vLLM_Sglang_Bridge.ipynb)
2. Set **Runtime > Change runtime type > T4 GPU** (or **TPU v2**).
3. Set `REPO_ID` to a Hugging Face model (e.g., `WeiboAI/VibeThinker-3B`).
4. Click **Runtime > Run all** (`Ctrl+F9`).
5. Copy the `pinggy.net` URL and paste it into your local config.

### Connect Your Local Tool

Once the tunnel is established, the notebook outputs a public HTTPS URL. Use it to configure your local tool:

#### Claude Code (CLI)

Add to `~/.claude/settings.json` (or `.claude/settings.json` in your project root):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://<your-tunnel-url>",
    "ANTHROPIC_AUTH_TOKEN": "dummy",
    "ANTHROPIC_MODEL": "your-model-name"
  }
}
```

#### Continue (VS Code Extension)

Update your Continue `config.yaml`:

```yaml
name: Local AI
version: 1.0.0
schema: v1

models:
  - name: Google Colab
    provider: openai
    model: your-model-name
    apiBase: https://<your-tunnel-url>/v1
    apiKey: dummy

context:
  - provider: code
  - provider: docs
  - provider: diff
  - provider: terminal
```

## Configuration Reference

| Parameter                    | LM Studio | Ollama | vLLM      | Description                                               |
| ---------------------------- | --------- | ------ | --------- | --------------------------------------------------------- |
| `REPO_ID` / `MODEL_NAME` | ✅        | ✅     | ✅        | Model identifier (HF repo or Ollama name)                 |
| `CONTEXT_LENGTH`           | 30,000    | 40,000 | 60,000    | Minimum context length required for Claude Code           |
| `GPU_UTILIZATION`          | max       | auto   | 0.5 - 1.0 | GPU VRAM allocation (vLLM uses a custom slider 0.5 - 1.0) |

> [!IMPORTANT]
> **Claude Code requires a minimum context length of 30,000 tokens.** If `CONTEXT_LENGTH` is set below this threshold, Claude Code will not function — only **Continue (VS Code)** will work as a client. All notebooks display a warning if the value is set too low.

## Troubleshooting

<details>
<summary><strong>Colab session disconnects frequently</strong></summary>

Google Colab free tier sessions are ephemeral. They disconnect after ~90 minutes of inactivity or ~12 hours maximum runtime. When this happens:

1. Re-run the entire notebook.
2. Copy the new tunnel URL.
3. Update your local `settings.json` or `config.yaml` with the new URL.

**Tip:** Keep the Colab browser tab open and active to reduce idle disconnects.

</details>

<details>
<summary><strong>Model fails to load (out of VRAM)</strong></summary>

The free T4 GPU has **15 GB VRAM**. If your model exceeds this:

- **LM Studio:** Switch to a smaller quantization (Q4_K_M instead of Q8_0) or a smaller model.
- **Ollama:** Use a smaller model tag (e.g., `qwen3:4b` instead of `qwen3:8b`).
- **vLLM:** Reduce `GPU_UTILIZATION`, lower `CONTEXT_LENGTH`, or use a ≤ 3B parameter model.

</details>

<details>
<summary><strong>"Repository Not Found (404)" error</strong></summary>

- Verify the `REPO_ID` is spelled correctly (case-sensitive).
- Ensure the repository is public on Hugging Face.
- **LM Studio:** Confirm the repo contains `.gguf` files.
- **vLLM:** Confirm the repo contains `.safetensors` or model weights.

</details>

<details>
<summary><strong>Tunnel fails to establish</strong></summary>

- **Cloudflare:** Run `!cat cloudflared.log` to inspect errors. Try re-running only the tunnel cell.
- **Pinggy:** Run `!cat pinggy.log` to inspect errors. Pinggy tunnels may require a fresh SSH connection.
- If persistent, restart the Colab runtime and re-run all cells.

</details>

<details>
<summary><strong>Claude Code returns errors or times out</strong></summary>

- Set `API_TIMEOUT_MS` to a large value (e.g., `6000000`) in your `settings.json`. Colab inference is slower than cloud APIs.
- Verify the tunnel URL is reachable by visiting `https://<your-url>/v1/models` in your browser.
- Confirm the model is loaded by checking the notebook output.
- **Ollama backend:** Ensure the model alias is `claude-3-5-sonnet-20241022` to prevent unsupported thinking blocks.

</details>

<details>
<summary><strong>vLLM takes too long to start</strong></summary>

vLLM needs 2-5 minutes to initialize (loading weights, compiling CUDA kernels). The notebook polls for up to 5 minutes. If it still fails:

- Check `!cat vllm.log` for specific errors.
- Reduce `CONTEXT_LENGTH` or `GPU_UTILIZATION`.
- Ensure you're using a compatible model (standard HF format with SafeTensors).

</details>

## How It Works

1. **Inference Engine** — One of three backends (LM Studio, Ollama, or vLLM) is installed on the Colab VM and loads the model into GPU VRAM.
2. **API Gateway** — The engine serves an OpenAI-compatible API on localhost. For Ollama and vLLM, a LiteLLM proxy translates between Anthropic and OpenAI API formats.
3. **Secure Tunnel** — Cloudflare Quick Tunnel or Pinggy creates an HTTPS tunnel from the Colab localhost to a public URL.
4. **Local Connection** — Your local Claude Code, Continue, or any OpenAI-compatible client connects to this public URL as if it were a remote API.

## Project Structure

```
ClaudeColabLLMBridge/
├── Colab_LM_Studio_Bridge.ipynb     # LM Studio backend (GGUF models)
├── Colab_Ollama_Bridge.ipynb        # Ollama backend (Ollama Library models)
├── Colab_vLLM_Sglang_Bridge.ipynb   # vLLM backend (FP16 SafeTensors models)
├── README.md                        # This file
└── LICENSE                          # MIT License
```

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to:

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

## Acknowledgments

- [LM Studio](https://lmstudio.ai/) — Headless CLI daemon for GGUF model serving
- [Ollama](https://ollama.com/) — Lightweight LLM runtime and model registry
- [vLLM](https://docs.vllm.ai/) — High-throughput LLM serving engine with PagedAttention
- [LiteLLM](https://github.com/BerriAI/litellm) — API gateway for Anthropic-to-OpenAI translation
- [Cloudflare](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) — Free Quick Tunnels (no account required)
- [Pinggy](https://pinggy.io/) — SSH-based HTTPS tunneling service
- [Hugging Face](https://huggingface.co/) — Open model hosting and Hub API
- [Google Colab](https://colab.research.google.com/) — Free T4 GPU and TPU v2 access

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/ITZ-NIHALPATEL">ITZ-NIHALPATEL</a>
</p>
