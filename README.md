# Hi, I'm Moinak 👋

Self-taught AI engineer and founder of **[Inquro](https://inquro.co)**.

Inquro is a hiring assessment for engineers and AI researchers who build with AI. Candidates fix a real problem in a full working codebase in the browser, with AI coding agents built in. Every prompt and edit is recorded, the work is graded against hidden tests the candidate never sees, and they explain what they changed. I built the platform end to end, including the AI gateway with a cost budget per candidate and the AI researcher round, where candidates debug a model training run that misbehaves.

## What I work on

- **Fine-tuning and evaluation.** At LexiReview, a contract review engine for Indian law, I fine-tuned a PyTorch model to find and classify contract clauses, with explicit rules on top so it says "check this" instead of guessing when it isn't sure.
- **Evals for AI coding agents and AI graders.** Checking whether an agent's quick fix really works or only turns the visible tests green, and whether an automated grader can judge a candidate's explanation without rewarding confident tone.
- **Training-run debugging.** Finding the silent bugs that make a model look like it's learning when it isn't.
- **Shipping products.** Co-founded three startups as the technical co-founder and led a team of 10 engineers building software for paying clients.

## Projects

| Project | What it is |
|---|---|
| [broken-training-run](https://github.com/MoinakNaskar/broken-training-run) | A debugging puzzle: a tiny GPT whose training run looks perfect but hides four silent bugs (look-ahead leak, padded loss, LR schedule, attention scale). Runs on CPU, with checks and a full write-up. |
| [green-tests-wrong-fix](https://github.com/MoinakNaskar/green-tests-wrong-fix) | Do AI coding agents turn tests green with the wrong fix? 10 fresh tasks with hidden tests, a prompt ablation and confidence intervals. |
| [fix-explanation-grader](https://github.com/MoinakNaskar/fix-explanation-grader) | Can a model grade a candidate's explanation of a code fix without being fooled by a confident wrong answer? 21,000 graded explanations with held-out tasks and tone-controlled tests, comparing baselines, from-scratch Transformers, a fine-tuned DeBERTa-v3-small and an LLM judge. [Dataset](https://huggingface.co/datasets/Moinaknaskar/fix-explanations) and [model](https://huggingface.co/Moinaknaskar/fix-explanation-grader) on Hugging Face. |
| [indian-contract-clause-classifier](https://github.com/MoinakNaskar/indian-contract-clause-classifier) | InLegalBERT fine-tuned to classify clauses in Indian commercial contracts (arbitration, force majeure, governing law and more), trained on public contracts only. Model on [Hugging Face](https://huggingface.co/Moinaknaskar/indian-contract-clause-classifier). |

Most of my production work (Inquro, LexiReview, client projects) is in private repositories, so it shows up only as private contributions on the graph.

## Stack

Python · PyTorch · Hugging Face Transformers · TypeScript · Next.js · Node.js · Flutter

## Links

[inquro.co](https://inquro.co) · [Hugging Face](https://huggingface.co/Moinaknaskar)
