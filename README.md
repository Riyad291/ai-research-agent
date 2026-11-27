# AI Research Agent

# AI Research Agent

A Python-based AI research agent that uses Claude and LangChain to autonomously select tools, gather information from the web and Wikipedia, and generate structured research responses.

## Features

- Autonomous tool selection
- Web search with multiple fallback search engines
- Wikipedia integration
- Structured output using Pydantic
- Save research results to a text file

## Tech Stack

- Python
- LangChain
- Anthropic Claude
- Pydantic
- DuckDuckGo Search

## Getting Started

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file with your Anthropic API key:

   ```env
   ANTHROPIC_API_KEY=your_api_key
   ```

5. Run the application:

   ```bash
   python main.py
   ```

## Project Structure

- `main.py` — Agent configuration and execution
- `tools.py` — Search, Wikipedia, and file-saving tools
- `requirements.txt` — Project dependencies