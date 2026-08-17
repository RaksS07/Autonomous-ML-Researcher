# 🤖 Autonomous Agent Research & Optimization

## 📌 Project Overview

**Autonomous Agent Research** is an AI system that automatically improves an AI agent through repeated experiments.

Instead of manually changing prompts, tools, or agent logic, the system allows an AI coding agent to test different improvements, evaluate the results, and keep the changes that improve performance.

The project uses **LangSmith for evaluation and monitoring**.

---

## 🔄 How It Works

```text
AI Agent
   ↓
Make a Change
   ↓
Run Evaluation
   ↓
Check Score
   ↓
Improved? ── Yes → Keep Change
   │
   No
   ↓
Discard Change
   ↓
Try Again
```

The system continuously repeats this process and stores the results of every experiment.

---

## 🧠 What the System Optimizes

The AI agent can experiment with:

* ✍️ Prompts
* 🛠️ Tools
* 🧩 Agent architecture
* 🔄 Reasoning workflow
* ⚙️ Agent configuration

The evaluation dataset and evaluation system remain fixed so that different versions of the agent can be compared fairly.

---

## 🛠️ Technology Stack

| Component           | Technology           |
| ------------------- | -------------------- |
| **AI Framework**    | LangGraph, LangChain |
| **Evaluation**      | LangSmith            |
| **LLM**             | OpenAI / Anthropic   |
| **Language**        | Python               |
| **Version Control** | Git                  |
| **Observability**   | LangSmith Tracing    |

---

## 📁 Project Structure

```text
autoresearch/
│
├── agent.py        # AI agent being improved
├── run_eval.py     # Evaluation system
├── dataset.json    # Test cases
├── program.md      # Instructions for the coding agent
└── results.tsv     # Experiment history
```

---

## ⚡ Experiment Process

For every experiment, the system:

1. Reads the current agent and previous results.
2. Suggests an improvement.
3. Changes `agent.py`.
4. Runs the evaluation.
5. Compares the new score with the previous score.
6. Keeps the change if performance improves.
7. Reverts the change if performance gets worse.
8. Saves the experiment results.
9. Repeats the process.

---

## 📊 Evaluation

The agent is tested on a fixed dataset using **LangSmith evaluations**.

Each experiment receives a score based on the selected evaluation criteria. LangSmith also provides traces that can be used to understand how the agent performed.

This makes it possible to compare different versions of the agent and identify which changes actually improve performance.

---

## 🗂️ Customization

The project can be adapted to different types of AI agents.

### Q&A Agent

Test whether answers are correct and relevant.

### RAG Agent

Evaluate answer quality and document retrieval.

### Code Agent

Check generated code and test results.

### Customer Support Agent

Evaluate responses, categories, and priority levels.

The agent, dataset, and evaluation criteria can all be customized for the selected use case.

---

## 🚀 Setup

Install the required packages:

```bash
pip install langsmith langchain-openai langgraph
```

Set the required API keys:

```bash
export LANGSMITH_API_KEY=<your-key>
export LANGSMITH_TRACING=true
export OPENAI_API_KEY=<your-key>
```

Run the agent:

```bash
python agent.py "What is 2+2?"
```

Run the evaluation:

```bash
python run_eval.py
```

After the baseline evaluation, the autonomous experiment loop can be started using an AI coding agent such as **Claude Code, Cursor, or Codex**.

---

## 🎯 Key Features

* 🤖 Autonomous AI agent improvement
* 🧪 Automated experiment loop
* 📊 LangSmith-based evaluation
* 🔍 Detailed agent tracing
* 🔄 Automatic rollback of bad changes
* 📝 Experiment history and comparison
* 🛠️ Support for custom agents and datasets

---

## 💡 Use Cases

* Improving RAG agents
* Optimizing AI coding agents
* Testing different prompts
* Improving customer-support agents
* Optimizing tool-using agents
* Experimenting with agent architectures

---

## 👨‍💻 Project Author

**Made by Rakshit Swami**
**Indian Institute of Technology Bombay (IIT Bombay)**
