# Amirhossein Naderali

**Computer Engineering Graduate · LLM Reasoning, Efficient Inference & Distributed Training**  
*B.Sc. in Computer Engineering, University of Tabriz (Sep 2021 – Jun 2025 · GPA: 17.17/20, Top 10% · ~80% coursework via exchange at Amirkabir University of Technology)*

[![Research Website](https://img.shields.io/badge/Website-amirhoseinnaderali--pixel.github.io-111827?style=flat-square)](https://amirhoseinnaderali-pixel.github.io)
[![CV](https://img.shields.io/badge/CV-Academic_Resume-2563EB?style=flat-square)](https://amirhoseinnaderali-pixel.github.io/cv.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amirhossein_Naderali-0A66C2?style=flat-square)](https://ir.linkedin.com/in/amir-naderali-7aa75439a)
[![Email](https://img.shields.io/badge/Email-amirhosseinnaderali%40gmail.com-EA4335?style=flat-square)](mailto:amirhosseinnaderali@gmail.com)

---

### About Me

Computer Engineering graduate focused on **LLM reasoning**, **efficient inference**, and **model training**. Experienced in designing controlled experiments to evaluate reasoning strategies under fixed compute budgets, with an emphasis on execution-based verification, multi-model reasoning, and reproducible evaluation. Also interested in distributed fine-tuning, preference optimization (DPO), and knowledge distillation.

---

### Research & Work Experience

- **Research Assistant — Sharif University of Technology** *(Spring 2024 – Spring 2025 · Supervisor: Dr. Mohammad Hossein Rohban)*  
  Improved the robustness of vision-language models by mitigating spurious correlations; analyzed optimization dynamics and their impact on shortcut learning and representation robustness.
- **Research Intern — École Polytechnique Fédérale de Lausanne (EPFL), Switzerland** *(Summer 2023 · Supervisor: Prof. Amir Zamir)*  
  Expanded the modalities of **4M (Massively Multimodal Masked Model)** for multi-task vision learning.
- **Research Assistant — Amirkabir University of Technology** *(Fall 2022 – Spring 2023)*  
  Evaluated adversarial attacks on face recognition models and analyzed security vulnerabilities.
- **Intern & Python Developer — Tosan Techno AI Group** *(Summer 2022)*  
  Implemented a question-answering scenario for the **Pepper** humanoid robot (Aldebaran Robotics) and built a scalable FastAPI face-detection microservice.
- **Junior Python Developer — Institute for Research in Fundamental Sciences (IPM)** *(Jul 2022 – Dec 2022)*  
  Developed the **ORSVM** package implementing SVM classifiers with orthogonal polynomial kernels across the end-to-end ML pipeline.
- **Undergraduate Research Assistant — University of Tabriz** *(Sep 2021 – Jun 2022)*  
  Applied Bayesian inference and Thompson Sampling to multi-armed bandits in RL; surveyed Bayesian methods for an industry-specific recommendation system.
- **Teaching Assistant — University of Tabriz** *(2025)*  
  Algorithm Design, Data Mining, Theory of Languages and Automata, and Signals and Systems.

---

### Independent Research

| Study | Summary & Key Recorded Outcome |
| :--- | :--- |
| [**Efficient Reasoning in Language Models**](https://github.com/amirhoseinnaderali-pixel/efficient-reasoning-research) | Benchmarked inference-time reasoning strategies on 100 HumanEval-derived tasks; execution feedback improved hidden-test pass rate from **72% → 87%** at **2.2×** token cost. |
| [**Graph-Structured Reasoning**](https://github.com/amirhoseinnaderali-pixel/graph-structured-reasoning-research) | Evaluated graph-based candidate selection, achieving **61.5%** accuracy vs. **55.0%** baseline and **71.0%** with objective verification. |
| [**Training vs. Inference Compute**](https://github.com/amirhoseinnaderali-pixel/training-vs-inference-compute-research) | Benchmarked training–inference compute allocations under fixed compute, achieving **92% to 68%** hidden accuracy across five budget configurations. |
| [**Multi-Model Reasoning Research**](https://github.com/amirhoseinnaderali-pixel/multi-model-reasoning-research) | Compared multi-model collaboration, debate, refinement, and verification under a fixed inference budget using controlled hidden-test evaluation. |
| [**CTTR-VPS: Collective Test-Time Reasoning**](https://github.com/amirhoseinnaderali-pixel/Reasoning-Is-All-You-Need) | Multi-model program synthesis pipeline integrating planning, candidate selection, execution-based verification, and iterative debugging on IOI-style tasks. |
| [**VMAR-PS: Verified Multi-Agent ReAct**](https://github.com/amirhoseinnaderali-pixel/multi-agent-react-sandbox) | Sandboxed, test-driven multi-agent program synthesis framework with audited evaluation protocols for labeling and execution errors. |

---

### Selected LLM & Machine Learning Projects

- [**DPO Distributed Training Benchmark**](https://github.com/amirhoseinnaderali-pixel/DPO-Training-Benchmark-Performance-Comparison-of-Distributed-Training-Methods-for-LLMs) — Compared PyTorch, FSDP, DeepSpeed ZeRO-2, tuned ZeRO-2, and ZeRO-3 for DPO on `2× T4` GPUs (`TinyLlama-1.1B`, `HH-RLHF`); achieved **4.31 samples/s (+61.4% over baseline)**, reducing runtime from `336s → 208s` at `3.62 GB` VRAM.
- [**DistillLlama Curriculum**](https://github.com/amirhoseinnaderali-pixel/DistillLlama-Curriculum) — Four-stage training curriculum (instruction following, APPS/IOI, debugging, Magicoder-Evol) for `DeepSeek-R1-Distill-Llama-8B` using LoRA and Unsloth on a T4 GPU.
- [**Phi-4 → Qwen2.5-0.5B Distillation**](https://github.com/amirhoseinnaderali-pixel/Phi-to-Qwen-Knowledge-Distillation) — Two-stage logit distillation using top-50 teacher logits, cross-entropy + KL-divergence losses, and DeepSpeed ZeRO-2.
- [**Qwen2.5-Coder-14B PEFT**](https://github.com/amirhoseinnaderali-pixel/Fine-tune-Qwen2.5-Coder-14B-on-HumanEval-MBPP-using-LoRA) — Fine-tuned a 14B code model using 4-bit LoRA (`r=16, α=32`) with Unsloth on a 14 GB T4 GPU (`~12–13 GB` peak VRAM).
- [**LLM Exercises (T5 PEFT)**](https://github.com/amirhoseinnaderali-pixel/FineTune_T5_on_imdb) — Parameter-efficient fine-tuning for T5 (Soft Prompting, Adapters, LoRA, Full Fine-tuning) using PEFT, OpenDelta, and AdapterHub.
- [**Reinforcement Learning**](https://github.com/amirhoseinnaderali-pixel/RL) — Implemented and compared SAC, DQN, PPO, and REINFORCE across environments.
- [**Machine Learning Exercises**](https://github.com/amirhoseinnaderali-pixel/ML_course_practices) — Regression, classification, decision trees, neural networks, anomaly detection, and recommender systems.
- **Additional Projects:** [Mistral-7B Medical DPO](https://github.com/amirhoseinnaderali-pixel/dpo-mistal_7b-med-deepspeed-zero2-wandb) · [Multimodal RAG](https://github.com/amirhoseinnaderali-pixel/Multimodal_Rag) · [AutoTune Research Assistant](https://github.com/amirhoseinnaderali-pixel/AutoTune-Research-Assistant) · [Qwen2.5-3B Math Reasoning](https://github.com/amirhoseinnaderali-pixel/qwen-math-reasoning) · [Lingshu-7B Radiology VLM](https://github.com/amirhoseinnaderali-pixel/Lingshu7B_Finetuning)

---

### Technical Skills

- **Programming:** Python
- **Deep Learning:** PyTorch, Hugging Face Transformers, PEFT, LoRA/QLoRA, Unsloth, TensorFlow, Scikit-learn
- **LLM Training & Distributed Systems:** Fine-tuning, DPO, Knowledge Distillation, 4-bit/8-bit Quantization, DeepSpeed ZeRO-2/3, FSDP, Multi-GPU Training
- **Research & Evaluation:** Controlled Benchmarking, Fixed Compute Budgets, Hidden-Test Evaluation, Multi-Seed Experiments, Execution-Based Verification
- **LLM Systems & Tools:** RAG, LLM Agents, Reranking, Context Compression, Git, Docker, Linux, Jupyter, Weights & Biases

### Certificates

Natural Language Processing Specialization · Deep Learning Specialization · Machine Learning (Coursera) · Stanford CS231n: Deep Learning for Computer Vision

---

*Open to **PhD / Research positions** and **ML / LLM Engineering roles**.*
