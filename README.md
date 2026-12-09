<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:111B36,58:244A76,100:127D78&amp;height=135&amp;section=header&amp;text=Lingnian&amp;fontSize=54&amp;fontColor=ffffff&amp;fontAlignY=51" alt="Lingnian" width="100%" />
</p>

<h1 align="center">LLM Experimentation &amp; Data Engineering</h1>

<p align="center">
  <strong>Long-Context Evaluation · Multimodal Test Data · Single-GPU Fine-Tuning</strong>
</p>

<p align="center">
  <a href="#selected-work">Selected work</a> ·
  <a href="https://github.com/lingnianzero?tab=repositories">All repositories</a>
</p>

I build tooling for LLM experiments, with a focus on constructing long-context test inputs and adapting models on a single GPU. My public work covers synthetic dialogue generation, matched image conditions for multimodal evaluation, and parameter-efficient fine-tuning on AMD ROCm.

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
