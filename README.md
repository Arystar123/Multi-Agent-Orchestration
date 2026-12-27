# Multi-Agent Orchestration System

An AI-powered multi-agent research and content generation system built with **AgentSpan, Google Gemini, and Firecrawl**. This project demonstrates how specialized AI agents collaborate to research topics, analyze information, delegate tasks, and generate structured research reports.

## Overview

This project implements a multi-agent architecture where different AI agents collaborate to complete complex research tasks.

It supports four execution modes:

- **Sequential:** Agents execute tasks one after another.
- **Parallel:** Multiple specialized analysts work simultaneously.
- **Nested:** A multi-agent analysis team works alongside a research, writing, and editing pipeline.
- **Worker:** Runs the nested pipeline as a persistent AgentSpan worker.

## Architecture

### Specialized Agents

| Agent | Responsibility |
|---|---|
| Researcher | Searches the web and gathers relevant information. |
| Writer | Converts research notes into structured articles. |
| Editor | Improves clarity and content quality. |
| Market Analyst | Analyzes market opportunities and adoption trends. |
| Risk Analyst | Identifies technical, security, and operational risks. |
| Financial Analyst | Evaluates business models and financial impact. |
| Analysis Team | Coordinates and synthesizes parallel analyst outputs. |

### Execution Workflows

**1. Sequential Pipeline**

Researcher → Writer → Editor

**2. Parallel Execution**

Market Analyst + Risk Analyst + Financial Analyst → Analysis Team

**3. Nested Pipeline**

Analysis Team → Researcher → Writer → Editor

**4. Worker Mode**

Runs the nested pipeline through the AgentSpan runtime in blocking worker mode.

## Tech Stack

- Python
- uv – Python package and environment management
- AgentSpan – Multi-agent orchestration
- Google Gemini – Large Language Model
- Firecrawl – Web search and webpage scraping
- Python Dotenv – Environment variable management
- Pathlib – File and directory management

## Project Structure

```text
multi_agent_orchestration/
│
├── agents/
│   └── agent.py
│
├── reports/
│   └── generated research reports
│
├── .env
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd multi_agent_orchestration
```

### 2. Create a Virtual Environment

```bash
uv venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
uv add agentspan firecrawl-py python-dotenv
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
FIRECRAWL_API_KEY=your_firecrawl_api_key
```

Configure your Gemini credentials using the credential configuration supported by AgentSpan.

**Important:** Never commit API keys or your `.env` file to GitHub.

### 5. Run the Application

```bash
uv run python agents/agent.py
```

Select an execution mode when prompted:

```text
Mode ['nested', 'parallel', 'sequential', 'worker']:
```

Enter your research topic:

```text
Topic: AI Agents in Production
```

The system executes the selected workflow and saves the generated report inside the `reports/` directory.

## Generated Reports

Research reports are automatically saved in Markdown format.

Example:

```text
reports/
│
├── sequential-ai-agents-in-production.md
├── parallel-ai-agents-in-production.md
└── nested-ai-agents-in-production.md
```

Each report contains the generated research output and relevant sources gathered during the research process.

## Key Features

- Multi-agent collaboration and task delegation.
- Sequential and parallel agent execution.
- Nested agent orchestration.
- Automated web search using Firecrawl.
- Webpage scraping and content extraction.
- Specialized market, risk, and financial analysis.
- Automated article writing and editing.
- Markdown report generation.
- Agent execution monitoring through the AgentSpan dashboard.

## Future Improvements

- Add persistent conversation and research memory.
- Implement retry mechanisms for API rate limits.
- Add structured report evaluation.
- Introduce additional research and fact-checking agents.
- Improve error handling and execution logging.
- Support additional LLM providers.

## Learning Outcomes

- Multi-agent system design.
- Agent orchestration and coordination.
- Parallel task execution.
- Agent delegation and specialization.
- Tool calling and external API integration.
- Automated research workflows.
- LLM-powered content generation.

---

**Built with Python, uv, AgentSpan, Google Gemini, and Firecrawl.**
