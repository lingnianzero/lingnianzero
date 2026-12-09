<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:111B36,58:244A76,100:127D78&amp;height=135&amp;section=header&amp;text=Lingnian&amp;fontSize=54&amp;fontColor=ffffff&amp;fontAlignY=51" alt="Lingnian" width="100%" />
</p>

<h1 align="center">LLM Agents &amp; Applied AI Engineering</h1>

<p align="center">
  <strong>Agent Workflows · Retrieval &amp; Evaluation · Model Fine-Tuning</strong>
</p>

<p align="center">
  <a href="#itagent">ITAgent</a> ·
  <a href="#selected-work">Selected work</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="https://github.com/lingnianzero?tab=repositories">All repositories</a>
</p>

I build LLM applications and the tools to evaluate them. My work covers evidence-grounded agents, long-context multimodal test data, and parameter-efficient model adaptation on AMD ROCm.

## ITAgent

**An IT service desk agent with evidence-grounded troubleshooting and recoverable ticket submission.**

ITAgent is a local Web and CLI application that uses synthetic enterprise documentation to demonstrate multi-turn support for VPN, account access, and software permissions. It preserves task context across restarts and shows which tools and sources informed each decision.

- **Retrieval and tool use.** Combines hybrid search with local BGE embeddings and uses separate MCP services to look up knowledge and query service status.
- **User-confirmed ticketing.** Drafts tickets for user review. After confirmation, a LangGraph workflow and an idempotency ledger in SQLite can recover the original ticket if the submission response is lost.
- **End-to-end verification.** The documented Web acceptance run passed **11 of 11 scenarios across 44 turns**, using a live LLM, local BGE embeddings, and stdio MCP services.

[Repository](https://github.com/lingnianzero/ITAgent) · [One-minute demo](https://github.com/lingnianzero/ITAgent/blob/main/docs/assets/vpn-demo.mp4) · [Architecture](https://github.com/lingnianzero/ITAgent/blob/main/docs/architecture.md) · [Verification](https://github.com/lingnianzero/ITAgent/blob/main/docs/verification.md)

## Selected Work

### [Multi-Turn Dialogue](https://github.com/lingnianzero/Muti-turn-Dialogue)

**Synthetic test data for long-context and multimodal evaluation**

- Generates multi-turn dialogues with **10K, 20K, and 30K token targets**, with template variants that reveal or withhold names.
- Prepares matched image conditions for comparison. The Python pipeline normalizes source images, overlays text labels, and records how labeled inputs map to generated or alternate images in JSON.

[Dialogue generator](https://github.com/lingnianzero/Muti-turn-Dialogue/blob/main/generate_templates_with_llm_modified.py) · [Image preparation pipeline](https://github.com/lingnianzero/Muti-turn-Dialogue/tree/main/image-constructor)

### [Hello-ROCm](https://github.com/lingnianzero/Hello-ROCm)

**Single-GPU LoRA fine-tuning of Gemma 4 on AMD ROCm**

- Documents a workflow from ModelScope snapshots and local Parquet ingestion to LoRA fine-tuning with PyTorch, Transformers, PEFT, and TRL.
- Covers gradient checkpointing and mixed-precision settings for a single GPU.
- On the documented **400-example emotion classification test split**, accuracy rose from **62.5% to 91.5%** and macro F1 from **0.482 to 0.864** after fine-tuning.

[Read the experiment notes (中文)](https://github.com/lingnianzero/Hello-ROCm/blob/main/%E6%A8%A1%E5%9E%8B%E5%BE%AE%E8%B0%83.md)

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-244A76?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-244A76?style=for-the-badge&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Transformers-244A76?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face Transformers" />
  <img src="https://img.shields.io/badge/ROCm-244A76?style=for-the-badge&amp;logo=amd&amp;logoColor=white" alt="AMD ROCm" />
  <br />
  <img src="https://img.shields.io/badge/LangGraph-14645F?style=for-the-badge&amp;logo=langgraph&amp;logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-14645F?style=for-the-badge&amp;logo=modelcontextprotocol&amp;logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/SQLite-14645F?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Linux-14645F?style=for-the-badge&amp;logo=linux&amp;logoColor=white" alt="Linux" />
</p>

## Contribution Snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lingnianzero/lingnianzero/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lingnianzero/lingnianzero/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/lingnianzero/lingnianzero/output/github-contribution-grid-snake.svg" alt="Animated snake traversing Lingnian's GitHub contribution calendar over the past year" width="100%" />
  </picture>
</p>
