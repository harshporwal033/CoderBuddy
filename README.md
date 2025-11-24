# 🛠️ Coder Buddy

**Coder Buddy** is an AI-powered coding assistant built with [LangGraph](https://github.com/langchain-ai/langgraph).
It works like a multi-agent development team that transforms a natural language request into a complete, functional project — file by file — using real developer workflows.

---

## 🏗️ Architecture

* **Planner Agent** – Understands the request and generates a clear project plan.
* **Architect Agent** – Converts the plan into well-defined engineering tasks with context for each file.
* **Coder Agent** – Executes tasks, writes code, updates files, and uses available tools like a real developer.

<div style="text-align: center;">
    <img src="resources/coder_buddy_diagram.png" alt="Coder Agent Architecture" width="90%"/>
</div>

---

## 🚀 Getting Started

### Prerequisites

* Install **uv** (installation guide available [here](https://docs.astral.sh/uv/getting-started/installation/)).
* Create a **Groq** account and generate your API key [here](https://console.groq.com/keys).

---

### ⚙️ **Installation and Startup**

* Create a virtual environment using:

  ```bash
  uv venv
  ```

  and activate it using:

  ```bash
  source .venv/bin/activate
  ```

* Install the dependencies:

  ```bash
  uv pip install -r pyproject.toml
  ```

* Create a `.env` file and add the variables shown in `.sample_env`.

Once setup is complete, start the application with:

```bash
python main.py
```

---

## 🧪 Example Prompts

* Create a to-do list application using HTML, CSS, and JavaScript.
* Create a simple calculator web application.
* Create a blog API in FastAPI with a SQLite database.

---

**Built by Harsh Porwal**

