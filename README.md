# Agents
my learning on agentic ai

## Setup

- **Python**: uses the version in `.python-version` (currently `3.14.2`).
- **Env manager**: [`uv`](https://github.com/astral-sh/uv) with a `pyproject.toml` at the repo root.

### 1. Create your `.env`

Copy the example file and fill in your real key:

```bash
cp .env.example .env
```

Then edit `.env` and set:

```bash
OPENAI_API_KEY=sk-your-real-openai-key
```

`.env` is git-ignored; never commit real secrets.

### 2. Install dependencies with uv

From the repo root:

```bash
uv sync --group dev
```

This creates `.venv` and installs dev tools like Jupyter, pytest, ruff, and python-dotenv.

### 3. Run the YouTube Q&A notebook

1. Start Jupyter (using the uv-managed environment):

   ```bash
   uv run jupyter lab
   ```

2. In Jupyter Lab, open:

   - `YoutubeQ&A_Agent/YoutubeChatBot.ipynb`

3. The first cell:

   ```python
   from dotenv import load_dotenv
   load_dotenv(override=True)
   ```

   loads environment variables from your `.env` file. It expects `OPENAI_API_KEY` to be defined there. If the key is missing, it will optionally fall back to prompting you for the key and set `OPENAI_API_KEY` in the process environment.

