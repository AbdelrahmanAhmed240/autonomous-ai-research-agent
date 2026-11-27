# 🔬 Autonomous AI Research Agent

An autonomous AI research agent built with **LangChain, LangGraph, and LLMs**, using the **ReAct (Reasoning + Acting)** framework to intelligently select research tools, discover academic papers, search the web, and generate structured research reports.

The agent dynamically determines which tools are relevant to each research query instead of executing every available tool.

## ✨ Key Features

- 🧠 **Autonomous Research:** Analyzes research topics and independently determines how to investigate them.
- 🎯 **Intelligent Tool Selection:** Dynamically chooses the most relevant research tools based on the user's question.
- 🔍 **Multi-Source Research:** Combines web searches, academic databases, and background knowledge when needed.
- 📚 **Academic Paper Discovery:** Retrieves research papers and publication metadata through ArXiv and Semantic Scholar.
- 🔄 **Iterative Reasoning:** Uses the ReAct framework to reason, invoke tools, evaluate results, and continue research.
- 📑 **Research Synthesis:** Generates structured reports supported by retrieved evidence.
- ⚡ **Efficient Search:** Aims to minimize duplicate searches and unnecessary tool calls.

## 🧠 Architecture

The agent organizes its four specialized tools into three main research categories:

```text
                       USER RESEARCH QUERY
                                |
                                v
                     +----------------------+
                     |   RESEARCH AGENT     |
                     |       (LLM)          |
                     |   ReAct Framework    |
                     +----------------------+
                                |
                                v
                     INTELLIGENT TOOL SELECTION
                                |
              +-----------------+-----------------+
              |                 |                 |
              v                 v                 v
       +-------------+  +----------------+  +----------------+
       | WEB SEARCH  |  |    ACADEMIC    |  |   BACKGROUND   |
       |             |  |    RESEARCH    |  |   KNOWLEDGE    |
       +-------------+  +----------------+  +----------------+
              |                 |                 |
              v            +----+----+            v
          +--------+       |         |       +------------+
          | Tavily |       v         v       | Wikipedia  |
          +--------+   +-------+ +----------+ +------------+
                       | ArXiv | | Semantic |
                       |       | | Scholar  |
                       +-------+ +----------+
              |                 |                 |
              +-----------------+-----------------+
                                |
                                v
                     +----------------------+
                     |  EVIDENCE SYNTHESIS  |
                     +----------------------+
                                |
                                v
                     +----------------------+
                     |  RESEARCH REPORT     |
                     +----------------------+
```

### 🔧 Research Categories

| Category | Tool | Main Responsibility |
|---|---|---|
| 🌐 Web Search | Tavily | Recent developments, industry trends, implementations, and documentation. |
| 🎓 Academic Research | ArXiv | Scientific publications, recent preprints, architectures, and experimental methods. |
| 🎓 Academic Research | Semantic Scholar | Influential papers, citation information, and academic publication metadata. |
| 📖 Background Knowledge | Wikipedia | Definitions, foundational concepts, historical context, and introductory explanations. |

**Core Workflow:**

1. Receive and understand the research question.
2. Identify the type of information required.
3. Select the most relevant research tool or combination of tools.
4. Retrieve and evaluate information from selected sources.
5. Synthesize the findings into a structured research report.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | LLM and tool integration |
| LangGraph | Agent orchestration and execution workflow |
| ReAct | Reasoning and tool-use framework |
| Groq | LLM inference |
| OpenRouter | Alternative LLM provider |
| Tavily | Web research and search |
| ArXiv API | Academic paper discovery |
| Semantic Scholar API | Academic paper discovery and metadata |
| Wikipedia API | Foundational knowledge and background |

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AbdelrahmanAhmed240/autonomous-ai-research-agent.git
cd autonomous-ai-research-agent
```

### 2. Install Dependencies

```bash
pip install -U langchain langchain-groq langchain-community langgraph ddgs wikipedia "arxiv<4"
pip install -U langchain-tavily langchain-openai semanticscholar
```

### 3. Configure API Keys

Obtain API keys from the following providers:

- [Groq Console](https://console.groq.com/)
- [OpenRouter](https://openrouter.ai/)
- [Tavily](https://tavily.com/)

Configure your environment variables:

```python
import os

os.environ["GROQ_API_KEY"] = "YOUR_GROQ_API_KEY"
os.environ["OPENROUTER_API_KEY"] = "YOUR_OPENROUTER_API_KEY"
os.environ["TAVILY_API_KEY"] = "YOUR_TAVILY_API_KEY"
```

Only configure the keys required by your selected model provider and tools.

**Security:** Never commit actual API keys to GitHub. Use environment variables or a `.env` file excluded through `.gitignore`.

### 4. Run the Notebook

Open `Research_Agent_Workshop.ipynb` in Google Colab or Jupyter Notebook.

Execute the notebook cells in order to:

1. Install dependencies.
2. Configure API keys.
3. Initialize the LLM.
4. Configure research tools.
5. Define the research system prompt.
6. Build the ReAct agent using LangGraph.
7. Visualize the agent architecture.
8. Execute research queries.

## 🤖 Model Configuration

The notebook includes multiple model-provider configurations.

**Default — Groq**

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.2,
    max_tokens=4096,
    reasoning_effort="low"
)
```

**Alternative — OpenRouter**

The notebook also supports alternative models through `ChatOpenAI` using an OpenRouter-compatible API endpoint.

Model selection can be adjusted depending on availability, tool-calling compatibility, and provider usage limits.

## 📚 Research Tools

The agent has access to four specialized tools organized into three categories.

### 1. 🌐 Web Search — Tavily

Designed for retrieving current and practical information.

- Recent developments and industry trends.
- Technical documentation and implementations.
- Current benchmarks and real-world applications.

### 2. 🎓 Academic Research — ArXiv

Designed for discovering scientific publications and technical research.

- Recent scientific papers and preprints.
- AI/ML architectures and algorithms.
- Experimental methods and research findings.

### 3. 🎓 Academic Research — Semantic Scholar

Designed for academic paper discovery and research exploration.

- Influential and foundational research papers.
- Citation-based paper discovery.
- Publication years and academic metadata.

### 4. 📖 Background Knowledge — Wikipedia

Designed for foundational knowledge and introductory explanations.

- Basic definitions and concepts.
- Historical context.
- Background information.

**The agent does not need to call all four tools.** It selects the tools that best match the research requirements and combines them when complementary evidence is useful.

according to the research query.

## 🚀 Step 9: Live Demonstration / Research Queries

Test the agent on different research topics and observe how it autonomously selects appropriate tools based on the research requirements.

### Example 1 — Academic Literature Review

> Conduct a comparative academic literature review of Retrieval-Augmented Generation (RAG) and GraphRAG. Compare their architectures, evaluation methods, reported results, and research gaps.

### Example 2 — Recent AI Developments

> What are the recent advances in Test-Time Compute and Reasoning Models, including DeepSeek-R1 and OpenAI o-series?

### Example 3 — Influential Research Papers

> Identify the most influential foundational papers behind modern reasoning models and Test-Time Compute. Rank them by citations and explain their contributions.

### Example 4 — AI Agent Architectures

> Explain the evolution of AI agents, from traditional LLM-based agents to autonomous agentic systems, including RAG, tool calling, and multi-agent workflows.

## 📑 Research Report Structure

For substantial research questions, the agent aims to organize its findings into:

- Executive Summary
- Key Findings & Analysis
- Supporting Academic Evidence
- Practical Applications
- Limitations and Research Gaps
- References & Sources Consulted

The report structure adapts to the research question.

## 👨‍💻 Author

**Abdelrahman Ahmed**

AI Engineer | AI Agents & Agentic Systems | RAG & Information Retrieval

- [GitHub](https://github.com/AbdelrahmanAhmed240)
- [LinkedIn](https://linkedin.com/in/abdelrahman-ahmed-729aba256)
- [Portfolio](https://abdelrahmanahmed-portfolio.vercel.app/)


*Built as a hands-on exploration of autonomous research agents, LLM orchestration, and intelligent tool selection.*
