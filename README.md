# 🤖 Agentic RAG Research Assistant

An AI-powered research assistant that combines **Retrieval-Augmented Generation (RAG), Agentic AI, and Large Language Models (LLMs)** to analyze research papers, retrieve relevant information, compare findings, and generate structured research insights.

## 📌 Project Overview

The Agentic RAG Research Assistant is designed to simplify research paper analysis using intelligent document retrieval and autonomous AI agents.

Unlike traditional RAG systems that follow a fixed retrieval-and-generation pipeline, this project uses an AI agent that dynamically selects tools to search research papers, summarize content, compare findings, and generate research reports.

The system processes research papers in PDF format, extracts meaningful information, generates embeddings, and stores them in a FAISS vector index for semantic retrieval.

## 🎯 Objectives

- Automate research paper analysis using AI.
- Retrieve relevant information from uploaded research documents.
- Extract structured metadata from research papers.
- Summarize individual research papers.
- Compare methodologies and findings across multiple papers.
- Identify potential research gaps.
- Generate structured research reports using LLMs.

## ✨ Key Features

- **PDF Document Processing:** Extract text and information from research papers.
- **Semantic Search:** Retrieve relevant research content using vector embeddings.
- **Agentic Reasoning:** Dynamically select tools based on user queries.
- **Research Summarization:** Generate concise summaries of research papers.
- **Paper Comparison:** Compare research methodologies, findings, and limitations.
- **Research Gap Analysis:** Identify common themes, contradictions, and potential research directions.
- **Report Generation:** Generate structured Markdown research reports.

## 🏗️ System Architecture

```text
             User Research Query
                     |
                     v
              Research Agent
                     |
                     v
             ReAct Reasoning Loop
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Search     Summary    Compare
        Tool       Tool       Tool
          |          |          |
          +----------+----------+
                     |
                     v
              FAISS Vector Index
                     |
                     v
            Retrieved Information
                     |
                     v
             DeepSeek LLM
                     |
                     v
             Final Research
                  Answer
                     |
                     v
             Report Generation
```

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| AI Model | DeepSeek |
| Agent Framework | LangChain |
| Vector Database | FAISS |
| Embeddings | Sentence Transformers |
| PDF Processing | PyPDF |
| Data Validation | Pydantic |
| Environment Management | Python-dotenv |
| API Integration | DeepSeek API |

## 📂 Project Structure

```text
Agentic-RAG-Research-Assistant/
│
├── 03-research-agent/
│   ├── data/
│   │   └── papers/
│   ├── reports/
│   ├── src/
│   │   ├── paper_parser.py
│   │   ├── paper_indexer.py
│   │   ├── research_agent.py
│   │   ├── gap_analyzer.py
│   │   ├── report_generator.py
│   │   └── tools/
│   ├── .env.example
│   ├── requirements.txt
│   ├── main.py
│   └── README.md
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/NaveenNani25/Agentic-RAG-Research-Assistant.git
cd Agentic-RAG-Research-Assistant
```

### 2. Navigate to the project

```bash
cd 03-research-agent
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure API credentials

Create a `.env` file using `.env.example` and configure:

```env
DEEPSEEK_API_KEY=your_deepseek_api_key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-v4-flash

PAPERS_DIR=data/papers
```

Never upload your actual API key or `.env` file to GitHub.

### 6. Add Research Papers

Place your research papers in:

```text
data/papers/
```

Supported input: PDF research papers.

### 7. Run the Research Assistant

Ask a research question:

```bash
python main.py --papers-dir data/papers --query "What are the main RAG techniques discussed across these papers?"
```

Interactive mode:

```bash
python main.py --papers-dir data/papers --interactive
```

Generate a research gap report:

```bash
python main.py --papers-dir data/papers --topic "Retrieval-Augmented Generation and Transformer-based NLP" --report --output reports/rag_research_report.md
```

## 🔍 Example Use Cases

- Summarizing research papers.
- Understanding research methodologies.
- Comparing findings from multiple papers.
- Exploring Retrieval-Augmented Generation techniques.
- Identifying research limitations.
- Generating research gap analysis reports.

## 🚀 Future Enhancements

- Integrate advanced document retrieval techniques.
- Add explainable AI capabilities.
- Implement citation-based answer generation.
- Integrate additional research paper sources.
- Improve agent orchestration and tool selection.
- Add an interactive Streamlit interface.
- Evaluate retrieval and answer quality.

## 📚 Learning Outcomes

- Understanding Retrieval-Augmented Generation.
- Working with vector embeddings and FAISS.
- Building AI agents using LangChain.
- Implementing tool-based reasoning with the ReAct approach.
- Integrating LLM APIs.
- Processing and analyzing research documents.
- Generating research insights using AI.

## 🔗 Original Project and Attribution

This repository includes the `03-research-agent` project from:

**Original Author:** Pranjali Srivastava

**Original Repository:** https://github.com/pranjalisr/Applied-RAG-Systems

This repository is maintained as a learning and portfolio project, with the intention of studying, understanding, and extending the existing implementation.

Please refer to the original repository for its license and attribution requirements.

---

**Developed and maintained by NaveenNani25**

GitHub: https://github.com/NaveenNani25
