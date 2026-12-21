# Amirhossein Naderali

**Machine Learning Researcher · LLM Reasoning & Compute-Efficient AI**  
*B.Sc. in Computer Engineering, University of Tabriz (GPA: 17.17/20, Top 10%) · Prospective PhD Applicant*

[![Research Website](https://img.shields.io/badge/Website-amirhoseinnaderali--pixel.github.io-111827?style=flat-square)](https://amirhoseinnaderali-pixel.github.io)
[![CV](https://img.shields.io/badge/CV-Academic_Resume-2563EB?style=flat-square)](https://amirhoseinnaderali-pixel.github.io/cv.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amirhossein_Naderali-0A66C2?style=flat-square)](https://ir.linkedin.com/in/amir-naderali-7aa75439a)
[![Email](https://img.shields.io/badge/Email-amirhoseinnaderali%40gmail.com-EA4335?style=flat-square)](mailto:amirhoseinnaderali@gmail.com)

---

### Research Focus

I study how to build **more reliable, compute-efficient reasoning in Large Language Models** under realistic hardware and inference budgets. My work combines controlled empirical studies with reproducible evaluation harnesses across four connected axes:

- **Test-Time Compute & Allocation:** Comparing training-time vs. inference-time compute budgets and measuring when objective external feedback (e.g., sandboxed execution) outperforms model self-assessment.
- **Structured & Multi-Model Reasoning:** Investigating graph-structured trajectory selection and fixed-budget multi-model collaboration.
- **Efficient Training & Alignment:** Distributed LLM fine-tuning (FSDP, DeepSpeed ZeRO-2), Direct Preference Optimization (DPO), LoRA, and reasoning-focused knowledge distillation.
- **Verified Agentic Systems:** Sandboxed multi-agent program synthesis with fail-closed execution and hidden-test isolation.

---

### Selected Research Portfolio

| Study | Core Research Question | Focus Areas |
| :--- | :--- | :--- |
| [**Training vs. Inference Compute**](https://github.com/amirhoseinnaderali-pixel/training-vs-inference-compute-research) | Under a fixed FLOPs budget (`1e15`), how should compute be split between fine-tuning and inference-time candidate generation? | `Test-Time Compute` `Scaling` `FSDP` |
| [**Efficient Reasoning**](https://github.com/amirhoseinnaderali-pixel/efficient-reasoning-research) | How do 7 fixed-budget inference strategies (C0–C6) compare under objective execution-based grading? | `Inference Efficiency` `Verification` `Ablations` |
| [**Graph-Structured Reasoning**](https://github.com/amirhoseinnaderali-pixel/graph-structured-reasoning-research) | Does modeling relationships across reasoning trajectories as a graph improve candidate selection over simpler aggregators? | `Graph Reasoning` `Selection` `Evaluation` |
| [**Multi-Model Reasoning**](https://github.com/amirhoseinnaderali-pixel/multi-model-reasoning-research) | Under a fixed inference budget, when does cross-model collaboration beat repeated sampling from a single model? | `Multi-Model` `Test-Time Compute` `Code Gen` |
| [**CTTR-VPS (`Reasoning-Is-All-You-Need`)**](https://github.com/amirhoseinnaderali-pixel/Reasoning-Is-All-You-Need) | Collective test-time reasoning pipeline for verified program synthesis on algorithmic benchmarks. | `Program Synthesis` `Verification` `LLM Agents` |
| [**VMAR-PS (`multi-agent-react-sandbox`)**](https://github.com/amirhoseinnaderali-pixel/multi-agent-react-sandbox) | Verified multi-agent ReAct problem-solving with isolated Docker execution sandboxes. | `Multi-Agent` `ReAct` `Docker Sandbox` |

---

### Systems, Fine-Tuning & Distillation Highlights

- [**DPO Distributed Training Benchmark**](https://github.com/amirhoseinnaderali-pixel/DPO-Training-Benchmark-Performance-Comparison-of-Distributed-Training-Methods-for-LLMs) — Systematic performance & memory comparison of Standard, FSDP, and DeepSpeed ZeRO strategies for DPO on multi-GPU setups.
- [**Phi-to-Qwen Knowledge Distillation**](https://github.com/amirhoseinnaderali-pixel/Phi-to-Qwen-Knowledge-Distillation) — Distilling step-by-step reasoning traces from a larger teacher model into a compact Qwen student model.
- [**Qwen2.5-Coder-14B LoRA Fine-Tuning**](https://github.com/amirhoseinnaderali-pixel/Fine-tune-Qwen2.5-Coder-14B-on-HumanEval-MBPP-using-LoRA) & [**Qwen2.5-3B Math Reasoning (GSM8K)**](https://github.com/amirhoseinnaderali-pixel/qwen-math-reasoning) — Parameter-efficient fine-tuning pipelines with anti-overfitting configs and benchmark evaluation.
- [**Lingshu-7B Radiology VLM Fine-Tuning**](https://github.com/amirhoseinnaderali-pixel/Lingshu7B_Finetuning) — Vision-language fine-tuning on IU X-Ray for structured clinical report generation (*Findings* & *Impression*).
- [**AutoTune Research Assistant**](https://github.com/amirhoseinnaderali-pixel/AutoTune-Research-Assistant) — Multi-platform research assistant indexing Hugging Face Hub, arXiv, and Kaggle for model/dataset/fine-tuning discovery.

---

### Technical Stack

- **ML & LLM Frameworks:** PyTorch, Hugging Face (`transformers`, `peft`, `trl`, `datasets`), DeepSpeed, FSDP, Unsloth, vLLM
- **Evaluation & Systems:** Docker sandboxing, reproducible experiment harnesses (`pytest`, `pyproject.toml`, W&B), Python, C++, Git, Linux

---

*Open to PhD positions and research collaborations in **LLM Reasoning**, **Test-Time Compute**, and **Efficient ML Systems**.*
