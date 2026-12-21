# Amirhossein Naderali

I study how language models generate and check code. When a program fails, how should a model spend its remaining tokens? It could sample another solution, repair the existing one or compare candidates using tests.

[Research website](https://amirhoseinnaderali-pixel.github.io/) · [Email](mailto:amirhosseinnaderali@gmail.com)

## Selected research

**[Execution feedback and inference cost](https://github.com/amirhoseinnaderali-pixel/efficient-reasoning-research)**<br>
I compared seven strategies on 100 HumanEval-derived tasks. The study reports 87% hidden-test success with execution feedback and 72% with a single generation. Feedback used about 2.2 times as many tokens. A comparison at equal token use would help isolate the effect of feedback.

**[Selecting a solution from the same candidates](https://github.com/amirhoseinnaderali-pixel/graph-structured-reasoning-research)**<br>
Graph aggregation scored 61.5% and similarity ranking scored 60.5%. The reported paired interval for the difference includes zero. Adding verification to graph aggregation raised the recorded score to 71.0%.

**[Training and sampling under a compute budget](https://github.com/amirhoseinnaderali-pixel/training-vs-inference-compute-research)**<br>
I compared five allocations of estimated compute between fine-tuning and generation. The outcome measures whether any candidate passes hidden tests. The number of attempts varies across allocations.

These results come from study summaries. The public repositories lack the complete task-level records needed to recompute these comparisons. The inference study includes a script for checking the accuracy–token frontier from its summary table.

## Evaluation and systems

- [Evaluator audit](https://github.com/amirhoseinnaderali-pixel/multi-agent-react-sandbox) — How empty outputs and API errors invalidated a historical program synthesis score.
- [Multi-model reasoning](https://github.com/amirhoseinnaderali-pixel/multi-model-reasoning-research) — Comparing collaboration with repeated sampling under an inference budget.
- [Collective program synthesis](https://github.com/amirhoseinnaderali-pixel/Reasoning-Is-All-You-Need) — Planning, generating and debugging C++ programs for IOI-style tasks.
- [Distributed preference training](https://github.com/amirhoseinnaderali-pixel/DPO-Training-Benchmark-Performance-Comparison-of-Distributed-Training-Methods-for-LLMs) — Comparing PyTorch, FSDP and DeepSpeed configurations on a dual-T4 system.

## Background

I studied Computer Engineering at the University of Tabriz, including exchange coursework at Amirkabir University of Technology. My earlier work included shortcut learning in vision-language models at Sharif University of Technology and multimodal learning with 4M at EPFL.
