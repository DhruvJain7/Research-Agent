# Multi-Agent Research Assistant 🤖 🔎 📖 ✍️

A fully autonomous AI system that thinks, searches, reads, and writes on its own. Instead of a single AI answering from memory, this project deploys a team of specialized intelligent agents that collaborate to produce a professional research report on any topic you provide.

This is not a simple chatbot or Q&A tool; it is a unified brain orchestrated through a shared memory system.

## 🚀 Live Demo

The application is successfully deployed on Streamlit. You can access the live version here:
**[Multi-Agent Research Assistant - Live App](https://research-agent-langchain77.streamlit.app/)**

## 🧠 How It Works

The system operates using four specialized AI agents working together in a unified pipeline:

1. **Search Agent 🔎:** Goes out on the live internet and finds the most relevant and recent sources.
2. **Reader Agent 📖:** Dives deep into the sources found, scraping and extracting meaningful content.
3. **Writer Agent ✍️:** Takes the gathered intelligence and crafts a well-structured, detailed report.
4. **Critic Agent 🧑‍⚖️:** Reviews the entire report, scores it, and provides feedback just like a senior researcher reviewing a junior's work.

## ⚙️ Tech Stack & Architecture

* **Frontend:** Streamlit
* **Orchestration:** Langchain (Modern LCEL pipeline)
* **Intelligence:** Large Language Models (LLMs)
* **Core Language:** Python 100%

## 📂 Repository Structure

* `app.py`: The main Streamlit application file containing the user interface.
* `agents.py`: Contains the logic and initialization for the Search, Reader, Writer, and Critic agents.
* `pipeline.py`: Defines the LangChain LCEL pipeline that connects the agents and orchestrates the sequential workflow.
* `tools.py`: Defines the specific tools used by the agents (e.g., internet search, web scraping utilities).
* `requirements.txt`: The list of Python dependencies required to run the project.

## 🛠️ Local Installation

1. **Clone the repository:**
```bash
git clone https://github.com/DhruvJain7/Research-Agent.git
cd Research-Agent

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Set up Environment Variables:**
Ensure you configure any required API keys (such as OpenAI/Anthropic keys for the LLM, and search APIs for the Search Agent) in your environment variables before running.
4. **Run the Streamlit app:**
```bash
streamlit run app.py

```
