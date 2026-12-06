# Text-to-SQL Agent

An end-to-end Text-to-SQL pipeline built with **LangChain (LCEL)**, **SQLite (`Chinook.db`)**, and **Google Gemini** (with optional OpenAI and Hugging Face support) that converts natural-language questions into SQL queries, executes them against a relational database, and returns natural-language answers.

## Architecture

1. **Schema Introspection (`get_schema`)**: Extracts `CREATE TABLE` DDL, primary keys, and foreign-key relationships across all 11 tables in `Chinook.db` (`sample_rows_in_table_info=0`).
2. **SQL Generation (`write_sql_query`)**: Prompts the LLM with the live database schema and user question, then strips any accidental markdown code fences via `_clean_sql`.
3. **Query Execution & Synthesis (`answer_user_query`)**: Executes the generated SQL query against `Chinook.db` and converts the SQL result into a human-readable response.

## Setup

1. Create and activate a Python 3.11+ virtual environment:
   ```bash
   python3 -m venv harsh-env
   source harsh-env/bin/activate
   pip install -r requirements.txt
   ```

2. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Add your `GEMINI_API_KEY` (or `OPENAI_API_KEY` / `HUGGINGFACEHUB_API_TOKEN`) to `.env`.

3. Run the notebook:
   - Open `agent.ipynb`, select the `harsh-env` Python kernel, and run all cells; or
   - Execute from the terminal:
     ```bash
     jupyter execute agent.ipynb --inplace
     ```
