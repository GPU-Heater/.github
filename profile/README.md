# 🚀 GPU-Heater

### Your Private, All-in-One Local AI Workstation

Turn your local GPU into a unified AI workspace. **GPU-Heater** brings local language models, coding assistance, multimodal generation, and document intelligence together in one interface — powered by local engines such as **Ollama** and **ComfyUI**.

Instead of juggling disconnected AI tools, browser tabs, scripts, and complex ComfyUI node graphs, GPU-Heater gives you a single workspace designed around local execution, privacy, and efficient hardware management.

[Explore all GPU-Heater repositories](https://github.com/GPU-Heater?tab=repositories)

---

## ✨ What can GPU-Heater do?

### 🧠 Local AI Workspace

- **Chat & Reasoning:** Use your selected Ollama model for conversations, deep reasoning, helper operations, and prompt enhancement.
- **Specialized Model Profiles:** Switch between models suited to everyday orchestration, deep reasoning, and repository-scale coding.
- **Prompt Enhancement:** Turn natural-language requests into structured configurations for multimodal workflows.
- **User Profiles:** Keep conversations, settings, uploads, generated media, and knowledge bases separated by profile.

### 🎨 Multimodal Studio

GPU-Heater integrates pre-configured, headless ComfyUI workflows directly into the workspace. No manual node routing is required.

- Text-to-Image generation
- Image-to-Video and Text-to-Video generation
- Image outpainting and object removal
- Audio generation and sound effects
- Speech transcription and multilingual text-to-speech
- 3D mesh reconstruction

You can configure workflow parameters such as aspect ratio, padding, and seeds before execution.

### 📚 Knowledge & Research

- **Local Document RAG:** Index PDF, DOCX, PPTX, XLSX, and source-code repositories.
- **ChromaDB Integration:** Retrieve relevant information from locally indexed documents.
- **Web & RSS Intelligence:** Optionally augment local knowledge with live web searches and custom RSS/Atom feeds.
- **Archive Search:** Connect to a compatible ZIM archive research service.

### 💻 Coding Assistance

GPU-Heater's coding tools bring AI assistance into your development environment:

- Fill-in-the-Middle (FIM) code completion
- Error analysis and debugging
- Code explanation and refactoring
- Workspace and project inspection
- Project architecture generation
- Test generation and knowledge-base training

The coding integrations use the configured main Ollama model rather than requiring a separate Coder Mode in the main chat interface.

---

## 🎬 See GPU-Heater in Action

The following demonstrations are hosted separately from the application repository to keep the individual project repositories lean.

### Image Generation

<p align="center">
  <img src="assets/demo-imgen.gif" alt="GPU-Heater Multimodal Image Generation Demo" width="100%">
</p>

### Local Document RAG

<p align="center">
  <img src="docs/assets/demo-rag.gif" alt="Local Document RAG & Analysis Demo" width="100%">
</p>

### IDE Coding Assistant

<p align="center">
  <img src="docs/assets/demo-vscode.gif" alt="Native VSCode Extension Explain Code Demo" width="100%">
</p>

---

## 🧩 The GPU-Heater Ecosystem

GPU-Heater is more than a standalone AI workspace. Its companion projects extend local AI capabilities into other tools and workflows.

### The Great Box

A local ZIM archive reader and research interface.

- Browse and search large local ZIM archives.
- Read articles and translate selected passages with Argos Translate.
- Let an Ollama-powered research service search local archives and prepare answers with archive and article references.
- Access archive research through an HTTP API.

The Great Box is a companion knowledge and research tool, not a replacement for the main GPU-Heater interface.

### IDE Integrations

Use GPU-Heater's coding backend from the editor you already work in:

| Integration      | Environment        |
| ---------------- | ------------------ |
| GPU-Heater Coder | Visual Studio Code |
| GPU-Heater Coder | Visual Studio      |
| GPU-Heater Coder | JetBrains IDEs     |
| heater-ai.nvim   | Neovim             |

These extensions provide coding assistance such as FIM completion, inline code actions, chat, and workspace inspection. They connect to the GPU-Heater backend.

[Browse the GPU-Heater repositories](https://github.com/GPU-Heater?tab=repositories) to find each integration and its installation instructions.

---

## 🔒 Local-First by Design

GPU-Heater is designed to keep your AI workspace and personal data on your own machine.

- The main GPU-Heater application uses local services such as Ollama and ComfyUI.
- Its main backend operates through the local loopback address `127.0.0.1:2004`.
- Conversations, source code, documents, and generated media are stored in local profile directories.
- Web and RSS features are optional additions when you want access to external information.

**Your machine, your models, your data.**

---

## ⚙️ Hardware Expectations

GPU-Heater is designed primarily for personal workstations and single-user homelab environments, not concurrent enterprise workloads.

Large language models and multimodal pipelines can require substantial RAM, VRAM, and disk space. GPU-Heater uses hardware locking and sequential VRAM offloading to reduce out-of-memory failures, but this can make some operations take minutes rather than seconds.

For larger models and workflows, a fast NVMe swap/pagefile is strongly recommended. The main project's documentation provides further hardware and setup details.

> ⚠️ GPU-Heater is in active development (Alpha v0.1.0). Hardware behavior may vary between systems.

---

## 📦 Explore the Projects

Whether you want a complete local AI workspace, a research tool for offline archives, or coding assistance inside your IDE, explore the GPU-Heater ecosystem:

[**GPU-Heater — All Repositories**](https://github.com/GPU-Heater?tab=repositories)

---

*GPU-Heater is open-source software. The main GPU-Heater project is licensed under GNU AGPLv3. Refer to the license and documentation in each repository for its applicable terms.*
