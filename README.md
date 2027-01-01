<div align="center">

# Ajax

A small local model that gets things done in Odysseus, on your own computer.

[What You Get](#what-you-get) · [Models](#models) · [Security](#security)

</div>

<div align="center">
  <a href="../../releases/latest">
    <img width="1200" alt="Ajax by PewDiePie: free local AI agent (9B LLM based on Qwen 3.5). Self-hosted private AI assistant with tool calling, web search, email, calendar and files. Runs on NVIDIA GPUs and Apple Silicon Macs." src="assets/scst942ow6.jpg" />
  </a>
</div>

- **Local.** The model runs on your machine, with no subscription.
- **Built for tools.** Qwen 3.5 9B, trained on Odysseus tasks.
- **Small.** Downloads start at 5.8 GB, plus a 0.35 GB adapter.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [ajax-x64.7z](../../releases) | Run installer → launch Ajax |
| **Linux x64** | [ajax-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [ajax-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

Open Odysseus at `http://localhost:7011`, go to **Cookbook**, download Ajax and launch it.

## What You Get

- **Web.** Search and browse for answers.
- **Email.** Get help with your inbox.
- **Calendar and notes.** Book events and keep to-dos.
- **Files.** Read and work with files you share.
- **Tool Router.** A 0.8B model picks the 8 best tools at each step.

## Models

| Version | Size | For |
|---|---|---|
| **GPTQ Int4 (recommended)** | 11.9 GB | NVIDIA cards |
| GGUF | 5.8 or 9.8 GB | Macs and smaller cards |
| MLX 4-bit / 8-bit | 7.5 / 10.4 GB | Macs with MLX |
| Full size | 19.3 GB | 48 GB cards |

Every version needs the adapter. Ajax is trained for Odysseus, so other apps are not recommended.

## Benchmarks

| Test | Base in OpenClaw | Base in Odysseus | Ajax |
|---|---|---|---|
| GAIA | 26.2 | 39.7 | 54.7 |
| BrowseComp | 8.0 | 13.0 | 31.0 |
| WideSearch | 32.3 | 44.3 | 51.3 |

Base is Qwen 3.5 9B with refusals removed and no training. Results are the author's own.

## Security

Ajax has its refusals removed, and Odysseus starts with full access on and the prompt-injection guard off. Before you connect email, open **Settings → Agent Tools → Agent**:

1. Turn full access off.
2. Turn the prompt-injection guard on.
3. Keep tool approval on **Always ask**.

Check important actions. Ajax may report a calendar event that it did not create.

## License

Apache 2.0 (model weights).
