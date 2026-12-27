---
title: "Satyrn Models 0.2 is out, and what's coming in 0.3"
date: 2026-12-27
authors:
  - pauleveritt
categories:
  - Announcements
tags:
  - community
description: "What shipped in Satyrn Models 0.2, what is coming in 0.3, and how newcomers can join Michał Karzyński and the team."
---

Satyrn Models 0.2 is out, with new and updated models based on Qwen 3.8 and Mellum 2.1.
You can find them at
[Satyrn AI on Hugging Face](https://huggingface.co/satyrn-ai).

<!-- more -->

## What's in 0.2

This release is about agentic work: helping a small local model use tools and
take several steps inside a coding agent, not just answer a single question.

### Models

We published two v0.2.0 models, each with a GGUF version for local inference
tools:

- [Qwen3.8-27B-v0.2.0](https://huggingface.co/satyrn-ai/Qwen3.8-27B-v0.2.0)
  ([GGUF](https://huggingface.co/satyrn-ai/Qwen3.8-27B-v0.2.0-GGUF))
- [Mellum2.1-12B-A2.5B-Thinking-v0.2.0](https://huggingface.co/satyrn-ai/Mellum2.1-12B-A2.5B-Thinking-v0.2.0)
  ([GGUF](https://huggingface.co/satyrn-ai/Mellum2.1-12B-A2.5B-Thinking-v0.2.0-GGUF))

### Training data

We train in two ways. Continued pretraining (CPT) is further training on raw
text and code. Supervised fine-tuning (SFT) shows a model example prompts
alongside good answers.

- **Web framework code.** A new builder packages code from GitHub repositories
  for CPT. The 0.2 models trained on FastAPI, including its English docs and
  examples, along with Django, Flask, Pydantic, SQLAlchemy, Starlette, HTTPX and
  Healthchecks. Rich, Click, pytest and CPython went in too.
- **Agent sessions from the Python docs.** A new dataset generator turns the
  documentation into recorded sessions with the
  [Pi](https://pi.dev) coding agent, so a model can learn from examples of the
  work being done step by step.
- **Better reasoning traces.** The reasoning traces in our Python docs data,
  the worked thinking that comes before an answer, have been improved.

### Benchmarks

- **Python Eval** grew from 32 tests to 80, giving a broader picture of what a
  model knows.
- **Agent Eval** is new, with 14 tests of how a model uses tools. It builds on
  work from the Satyrn Engine team.

The scores for both models are in the
[v0.2.0 release notes](https://github.com/satyrn-ai/satyrn-models/releases/tag/v0.2.0).

### Trainer and tools

- **Multi-turn rows.** The trainer now accepts multi-turn SFT rows. A training
  example can be a whole back-and-forth, which is what an agent session looks
  like.
- **Dataset viewer.** You can now review generated datasets in your browser.
- **Ideas before datasets.** Generating ideas is now its own step, run before a
  dataset is built from them.
- **Benchmarking checkpoints.** The new `satyrn-model-eval` command scores the
  checkpoints saved during training.
- **Model cards.** The descriptions on our Hugging Face model pages are now
  generated automatically.
- **An agent skill.** A skill is a set of instructions for a coding agent.
  This one teaches it to read training results in MLflow, which tracks our
  training runs.

## What's coming in 0.3

### Already merged

This work is in the repository, waiting for the next release.

- A dataset generator that turns GitHub pull requests into solved test-driven
  development (TDD) tasks.
- TDD training data built from FastAPI, MLflow and HTTPX pull requests.
- Training support for a Qwen 4 model, Qwen4-35B-A3B.

### In progress

- More Agent Eval tasks, going from 14 to 23.
- A dataset generator that turns project documentation into code examples,
  starting with the FastAPI docs.
- A skill for managing [Molab](https://molab.marimo.io) notebooks, marimo's
  hosted notebooks.
- A uv lockfile and workspace, so contributors can set up matching
  environments.

### Planned

- A model based on Mistral 5 Nano.
- A model scoreboard on Hugging Face.

## New to Satyrn Models?

What's up with this "Satyrn Models" thing?

We fine-tune small open-weight models to help with routine Python development
on your own laptop, without sending your code to the cloud. Python keeps
changing, and a model trained on old data gives old advice.

Our [0.1 release](satyrn-models-on-huggingface.md) brought models tuned for
Python 3.15 and 3.14: Qwen3.8-27B for 32 GB laptops and Ornith 1.5 9B for
16 GB laptops.

If you'd like to train one yourself, start with the
[fine-tuning tutorial](https://github.com/satyrn-ai/satyrn-models/blob/main/docs/trainer_tutorial.md).
You'll need a Linux machine with an Nvidia GPU, which can be a rented one. To
help in other ways, see [Get Involved](../../get-involved.md). We have a fun little
team that hangs out on Discord.

## Thank you, Michał

[Michał Karzyński](https://www.linkedin.com/in/micha%C5%82-karzy%C5%84ski-ba37a79/)
leads the Satyrn Models team, as he did for the 0.1 release. He also wrote much
of 0.2, including the web code dataset builder and the agent session generator.
Thank you, Michał, for the work of getting these models into people's hands,
for making room for newcomers to learn how it's done, and for being the
ringleader to bring all these results together.

Thank you too to the people whose contributions are in 0.2, including
[Britefury](https://github.com/Britefury), Andre van Zuydam, Thorin Tabor and
[dokato](https://github.com/dokato).
