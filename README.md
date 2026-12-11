# Lukáš Staník

I’m a master’s student in mathematical analysis at Charles University in Prague. I’m building **Local Math AI**, a research assistant students could run on their own PCs to explore open problems, find useful lemmas and spot gaps in proofs.

My first goal is to reach the medal cutoff on a past International Mathematical Olympiad paper with a model running on my 8 GB Radeon RX 7600 at home. I use university GPUs for larger experiments.

## Three experiments you can inspect

- **[Can you fine-tune a 9B model on an 8 GB GPU?](https://github.com/lukista4/consumer-gpu-llm)** I ran [LoRA experiments](https://github.com/lukista4/consumer-gpu-llm/blob/main/docs/LORA_FINETUNE_9B.md) with Qwen3.5-9B, llama.cpp and Vulkan. Two runs each reported 380 steps but processed only 379 training examples. The [investigation](https://github.com/lukista4/consumer-gpu-llm/blob/main/docs/TRAINER_OFF_BY_ONE.md) and [CPU tests](https://github.com/lukista4/consumer-gpu-llm/blob/main/tests/test_trainer_fix.py) show why the trainer skipped the first example and how the fix was checked.

- **[Can you trust a proof grader?](https://github.com/lukista4/judge-lab-public)** This [CPU demo](https://github.com/lukista4/judge-lab-public/blob/main/examples/demo_judge_checks.py) presents 30 synthetic pairs in both orders to catch simulated graders that favour the first answer or the longer one.

- **[When does faster decoding slow things down?](https://github.com/lukista4/llm-inference-levers)** In one Qwen3.5-9B study, speculative decoding delivered 1.80× the baseline speed per sequence with four active sequences. With 256 active sequences, that fell to 0.81×.

## Where I want to take this

I want to build a **“civilization of experts”** around a shared model. Suppose a student wants to move a limit inside an integral. One specialist could suggest the dominated convergence theorem. Another could use increasingly tall, narrow spikes to show why pointwise convergence alone isn’t enough. A third could look for an integrable bound that works for the whole sequence.

Future specialists could learn from both the proof and the counterexample. I’d test whether they produce more complete, correct proofs together than a single model with the same compute budget.

## How I work

I set the research questions, choose experiments and decide which changes to keep. AI agents I direct do most of the coding, experiment runs, analysis and documentation. I use Claude Code for implementation, Codex and Gemini for independent reviews, and automated tests to check the results. I report model grades separately from human assessments.
