# Multi-Agent Research Agent

An open-source research assistant that uses specialized AI agents to search the web, extract source content, write a structured report, and critique the result. The project includes a Streamlit interface for interactive use and a reusable Python pipeline for programmatic execution.

## Features

- Web research with Tavily Search
- Source selection and readable content extraction from web pages
- LLM-generated reports with introductions, findings, conclusions, and sources
- Automated report review with a score, strengths, and improvement areas
- Interactive progress and result views in Streamlit
- Reusable orchestration function for scripts and other Python applications

## Architecture

The application processes one research topic through four sequential stages:

```text
Research topic
	|
	v
Search Agent ------> Tavily web search
	|
	v
Reader Agent ------> URL fetch + content extraction
	|
	v
Writer Chain ------> Structured research report
	|
	v
Critic Chain ------> Score and actionable feedback
```

### Components

- `app.py` provides the Streamlit UI, manages session state, and displays each pipeline stage and its output.
- `src/agents/agents.py` configures the Groq-backed chat model, the search and reader agents, and the writer and critic chains.
- `src/tools/tools.py` defines the LangChain tools for Tavily search and web-page scraping. Scraping tries Trafilatura first, then Readability and BeautifulSoup fallbacks.
- `src/pipelines/pipelines.py` exposes `run_research_pipeline(topic)`, which runs the same search, reader, writer, and critic sequence from Python code.
- `main.py` contains a small command-line example for scraping a URL.

## Technologies

- **Python** for the application and orchestration
- **Streamlit** for the web interface
- **LangChain** for agents, tools, prompts, and output parsing
- **Groq** through `langchain-groq` for the chat model (`openai/gpt-oss-120b`)
- **Tavily** for web search
- **Requests** for HTTP requests
- **Trafilatura**, **Readability**, **BeautifulSoup**, and **lxml** for content extraction
- **python-dotenv** for local environment configuration
- **Rich** for terminal-friendly output

## Requirements

- Python `3.14` or newer, as specified in `pyproject.toml`
- A [Groq API key](https://console.groq.com/keys)
- A [Tavily API key](https://app.tavily.com/home)

## Installation

1. Clone the repository and move into the project directory:

   ```bash
   git clone https://github.com/Aman-ai-deep/Multi-agent-research-agent.git
   cd Multi-agent-research-agent
   ```

2. Create and activate a virtual environment:

   **Windows PowerShell**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   The project also includes dependency metadata in `pyproject.toml`, so package managers such as `uv` can use that file directly.

4. Create a `.env` file in the repository root:

   ```dotenv
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

   Keep `.env` private and do not commit API keys to source control.

## Usage

### Streamlit application

Start the interactive research assistant with:

```bash
streamlit run app.py
```

Enter a topic in the browser, then run the pipeline. The interface shows raw search and scraped content in expandable sections, followed by the generated report and critic feedback. Reports can be downloaded as Markdown files.

### Python pipeline

Use the reusable pipeline from Python:

```python
from src.pipelines.pipelines import run_research_pipeline

result = run_research_pipeline("How are AI agents being used in software development?")

print(result["report"])
print(result["feedback"])
```

The returned dictionary contains `search_results`, `scraped_content`, `report`, and `feedback`.

## Project Structure

```text
.
├── app.py                 # Streamlit application
├── main.py                # Small standalone scraping example
├── pyproject.toml         # Project metadata and dependencies
├── requirements.txt       # Pip requirements
├── LICENSE                # MIT license
├── src/
│   ├── agents/
│   │   └── agents.py      # Agents, prompts, and LLM chains
│   ├── pipelines/
│   │   └── pipelines.py   # Programmatic research workflow
│   └── tools/
│       └── tools.py       # Search and scraping tools
└── README.md
```

## Development Notes

- Search results are limited to five Tavily results per query.
- Extracted page content is capped at 5,000 characters before it is passed to the report writer.
- The reader agent receives the first 800 characters of the search agent output when selecting a source.
- Network access and valid API keys are required for an end-to-end run.

## Contributing

Contributions are welcome. For substantial changes, please open an issue first to discuss the proposed direction. Pull requests should include a concise description of the change and any relevant testing notes.

## License

This project is licensed under the [MIT License](LICENSE).
