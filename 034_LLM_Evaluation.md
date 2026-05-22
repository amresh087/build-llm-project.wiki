# Why LLM Evaluation is Difficult?

### Traditional ML:
* correct or wrong
* easy accuracy calculation

### LLM responses:
* subjective
* partially correct
* multiple valid answers possible

Example:

        “fast as lightning”
         vs
         “fast as bullet”

Both are acceptable. So evaluation becomes difficult.

# Three Main LLM Evaluation Methods

## Method 1 — MMLU Benchmark

MMLU = Massive Multitask Language Understanding

Tests:

* general knowledge
* reasoning
* domain understanding

Contains:

* 57 tasks
* STEM
* Law
* Biology
* Math
* Ethics
* Computer Science

Popular benchmark for LLMs.

## Method 2 — Human Evaluation

Humans manually compare:

* responses
* quality
* correctness

Pros:

very accurate

Cons:

* expensive
* slow
* subjective

## Method 3 — LLM-as-a-Judge

Another powerful LLM evaluates your LLM.

This video uses:

Llama 3 8B Instruct

Process:

1. Give instruction
1. Give expected output
1. Give model response
1. Ask larger LLM to score response


### “Ollama” is a tool that lets you run large language models (LLMs) locally on your own computer, instead of relying on cloud services like ChatGPT or other APIs.

### 🚀 Why people use it

* Privacy → your data stays on your device
* Offline use → no internet required after setup
* No API costs → free once models are downloaded
* Customization → tweak models or run different ones


### 📦 Common features

Pull models:

        ollama pull mistral

Run models:

        ollama run mistral

Create custom models with a Modelfile

REST API for developers:

        http://localhost:11434


## 🧩 Simple analogy

Think of Ollama like:

      “Docker for AI models” — it lets you download and run AI models locally with one command.

### [Ollama](https://ollama.com/?utm_source=chatgpt.com) itself is mostly open source (MIT license).

But the models you run inside Ollama can be:

* Open source / open-weight
* Partially open
* Proprietary (closed)

### ✅ Fully Open / Open-Weight Models

These can usually run fully offline on your machine.

Examples:

* Mistral
* Gemma
* DeepSeek
* Qwen

Many use:

* Apache 2.0
* MIT
* permissive licenses


### After install ollama run below command

      ollama run llama3



<img width="812" height="767" alt="Screenshot 2026-05-22 at 4 49 13 PM" src="https://github.com/user-attachments/assets/a7e7d3f7-d288-4ea2-92ec-d7fc9a8db74a" />

    