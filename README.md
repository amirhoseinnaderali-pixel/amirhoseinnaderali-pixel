# Amirhossein Naderali

**Machine Learning Researcher · LLM Reasoning & Compute-Efficient AI**  
*B.Sc. in Computer Engineering, University of Tabriz (GPA: 17.17/20, Top 10%; ~80% coursework completed via exchange at Amirkabir University of Technology) · Former Junior Developer at IPM · Prospective PhD Applicant*

[![Research Website](https://img.shields.io/badge/Website-amirhoseinnaderali--pixel.github.io-111827?style=flat-square)](https://amirhoseinnaderali-pixel.github.io)
[![CV](https://img.shields.io/badge/CV-Academic_Resume-2563EB?style=flat-square)](https://amirhoseinnaderali-pixel.github.io/cv.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amirhossein_Naderali-0A66C2?style=flat-square)](https://ir.linkedin.com/in/amir-naderali-7aa75439a)
[![Email](https://img.shields.io/badge/Email-amirhoseinnaderali%40gmail.com-EA4335?style=flat-square)](mailto:amirhoseinnaderali@gmail.com)

---

### Research Focus

I study how to allocate **fixed training and inference-time compute budgets** to build more reliable reasoning in Large Language Models. My work emphasizes controlled experimental protocols, hidden-test isolation, multi-seed evaluation, and reproducible execution harnesses across four connected axes:

- **Test-Time Compute & Allocation:** Measuring trade-offs between training compute and inference-time search/verification, and testing when objective execution feedback outperforms model self-assessment.
- **Structured & Multi-Model Reasoning:** Representing reasoning trajectories as graphs for candidate selection and evaluating fixed-budget cross-model collaboration.
- **Efficient Training & Alignment:** Distributed LLM fine-tuning (PyTorch FSDP, DeepSpeed ZeRO-2/3), Direct Preference Optimization (DPO), LoRA/QLoRA, and logit-level knowledge distillation.
- **Verified Agentic Systems:** Sandboxed multi-agent program synthesis with fail-closed execution and execution-guided iterative debugging.

---

### Selected Research Portfolio

| Study | Research Question | Key Recorded Outcome |
| :--- | :--- | :--- |
| [**Efficient Reasoning**](https://github.com/amirhoseinnaderali-pixel/efficient-reasoning-research) | How do 7 fixed-budget inference strategies (`C0–C6`) compare under objective execution-based grading? | Execution feedback (`C5`) improved hidden pass rate from **72% → 87%** at **2.2×** tokens (`100` tasks, `3` seeds). |
| [**Training vs. Inference Compute**](https://github.com/amirhoseinnaderali-pixel/training-vs-inference-compute-research) | Under a fixed `1e15` FLOPs budget (`A0–A4`), how should compute be split between fine-tuning and inference? | Observed hidden accuracy shifted **92% → 68%** from `10/90` to `90/10` train/inference split (model/benchmark-specific). |
| [**Graph-Structured Reasoning**](https://github.com/amirhoseinnaderali-pixel/graph-structured-reasoning-research) | Does modeling relationships across reasoning trajectories as a graph improve candidate selection? | Graph aggregation reached **61.5% vs. 55.0%** baseline, and **71.0%** combined with objective verification. |
| [**Multi-Model Reasoning**](https://github.com/amirhoseinnaderali-pixel/multi-model-reasoning-research) | Under a fixed budget, when does cross-model collaboration beat single-model repeated sampling? | Frozen `C0–C6` protocol across `100` tasks covering collaboration, debate, role specialization & verification. |
| [**CTTR-VPS (`Reasoning-Is-All-You-Need`)**](https://github.com/amirhoseinnaderali-pixel/Reasoning-Is-All-You-Need) | Can multi-model planning, objective selection & execution debugging improve IOI-style C++ synthesis? | Controlled `A0–A4` sandboxed evaluation harness measuring full-test correctness, token cost, and latency. |
| [**VMAR-PS (`multi-agent-react-sandbox`)**](https://github.com/amirhoseinnaderali-pixel/multi-agent-react-sandbox) | Does test-driven multi-agent ReAct refinement in isolated Docker sandboxes improve reliability? | Audited `C1–C5` execution harness with isolated hidden tests and fail-closed verification. |

---

### Systems, Fine-Tuning & Distillation Highlights

- [**DPO Distributed Training Benchmark**](https://github.com/amirhoseinnaderali-pixel/DPO-Training-Benchmark-Performance-Comparison-of-Distributed-Training-Methods-for-LLMs) — Compared Standard, PyTorch FSDP, and DeepSpeed ZeRO-2/3 for DPO on `2× T4` GPUs; tuned ZeRO-2 reached **4.31 samples/s (+61.4% over baseline)**, cutting runtime from `336s → 208s` at `3.62 GB` VRAM.
- [**Phi-4 → Qwen2.5-0.5B Knowledge Distillation**](https://github.com/amirhoseinnaderali-pixel/Phi-to-Qwen-Knowledge-Distillation) — Two-stage top-50 teacher logit distillation (`CE + KL`, `T=1.5`) with DeepSpeed ZeRO-2 to transfer reasoning behavior to a compact student.
- [**Qwen2.5-Coder-14B LoRA PEFT**](https://github.com/amirhoseinnaderali-pixel/Fine-tune-Qwen2.5-Coder-14B-on-HumanEval-MBPP-using-LoRA) & [**Qwen2.5-3B Math Reasoning (GSM8K)**](https://github.com/amirhoseinnaderali-pixel/qwen-math-reasoning) — 4-bit LoRA (`r=16, α=32`) with Unsloth on a single 14 GB T4 (`~12–13 GB` peak VRAM) and step-by-step benchmark evaluation.
- [**Mistral-7B Medical DPO**](https://github.com/amirhoseinnaderali-pixel/dpo-mistal_7b-med-deepspeed-zero2-wandb) & [**Lingshu-7B Radiology VLM**](https://github.com/amirhoseinnaderali-pixel/Lingshu7B_Finetuning) — Domain-specific alignment with DeepSpeed ZeRO-2 + W&B, and vision-language fine-tuning on IU X-Ray for structured clinical reports.
- [**AutoTune Research Assistant**](https://github.com/amirhoseinnaderali-pixel/AutoTune-Research-Assistant) & [**Multimodal RAG**](https://github.com/amirhoseinnaderali-pixel/Multimodal_Rag) — Multi-platform research discovery across Hugging Face, arXiv & Kaggle, and multimodal PDF retrieval.

---

### Research & Engineering Background

- **Undergraduate Research Assistant**, *University of Tabriz* — Deep Bayesian Neural Networks & Thompson Sampling for multi-armed bandits.
- **Junior Python Developer**, *Institute for Research in Fundamental Sciences (IPM), Tehran* — Built `ORSVM` (SVM classifiers with orthogonal polynomial kernels).
- **Teaching Assistant**, *University of Tabriz* — Algorithm Design, Data Mining, Theory of Languages & Automata, Signals & Systems.

### Technical Stack

- **ML & Distributed Training:** PyTorch, Hugging Face (`transformers`, `peft`, `trl`, `datasets`), DeepSpeed ZeRO-2/3, FSDP, Unsloth, bitsandbytes
- **Evaluation & Systems:** Controlled fixed-budget harnesses, Docker sandboxing, `pytest`, Weights & Biases, Python, C++, Git, Linux

---

*Open to PhD positions and research collaborations in **LLM Reasoning**, **Test-Time Compute**, and **Efficient ML Systems**.*
