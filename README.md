# Memory 1: Production Memory (Session 1)

An LLM remembers nothing between calls. In this session we give a chatbot memory in two steps:

1. **History list.** Keep the conversation in a Python list and send the whole list on every call.
2. **Redis.** Move that list out of the process and into Redis, so it survives restarts and can be shared by more than one server.

## What's in this repo

| File | What it is |
| --- | --- |
| `history_list_demo.ipynb` | The history list: watch it grow 1 → 3 → 5 → 7 messages, and see the model remember your name only because turn 1 is still in the list. |
| `redis_demo.ipynb` | Store messages in a Redis list with `LPUSH`, read them back with `LRANGE`, and turn them back into LangChain messages. |
| `.env.example` | Template for your API key and Redis URL. Copy it to `.env`. |
| `requirements.txt` | Python packages for both notebooks. |

> The two notebooks are added during the live session. If you don't see them yet, pull again after class.

## Setup

You need **Python 3.10+**, an **OpenRouter API key**, and a **Redis database** (a free [Upstash](https://upstash.com) database works, or run Redis locally).

### 1. Clone the repo

```bash
git clone https://github.com/kartikgupta98/memory-1-session-1.git
cd memory-1-session-1
```

Or click **Code → Download ZIP** on GitHub and unzip it.

### 2. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the packages

```bash
pip install -r requirements.txt
```

### 4. Create your `.env`

Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Open `.env` and fill in:

- `OPEN_ROUTER_API_KEY`: your key from https://openrouter.ai/keys
- `REDIS_URL`: from your Upstash database page (starts with `rediss://`), or `redis://localhost:6379` for local Redis

**Never commit `.env`.** It is already listed in `.gitignore`.

### 5. Open the notebooks

Use either VS Code or Jupyter in the browser.

**VS Code:** open the folder, open a notebook, click **Select Kernel** (top right) → **Python Environments** → **.venv**, then choose **Run All**. You need the **Python** and **Jupyter** extensions.

**Jupyter in the browser:** with the venv still active, run:

```bash
jupyter notebook
```

Your browser opens on the project folder. Open a notebook and choose **Run → Run All Cells**. Because Jupyter is installed in the venv, it already uses the venv's packages.

Run the notebooks in this order:

1. `history_list_demo.ipynb`
2. `redis_demo.ipynb`

## What to look for

**`history_list_demo.ipynb`**

- The count line under each turn goes **1 → 3 → 5 → 7**: every turn adds a question and an answer.
- In turn 3 the model knows your name only because turn 1 is still in the list it receives.

**`redis_demo.ipynb`**

- In the `LRANGE` output the **AI message comes first**, even though the human spoke first. `LPUSH` adds to the front of the list, so Redis stores **newest first**. Reverse the list before sending it to the model.
- In the Upstash **Data Browser**, refresh to see the `user_id:session_id` key.

## No Upstash? Run Redis locally

With Docker (any OS):

```bash
docker run -p 6379:6379 redis
```

macOS with Homebrew:

```bash
brew install redis && redis-server
```

Then set `REDIS_URL=redis://localhost:6379` in `.env`.

## Troubleshooting

- **`KeyError: 'OPEN_ROUTER_API_KEY'`**: `.env` is missing or the key is empty. Check that `.env` sits next to the notebooks.
- **`redis.exceptions.ConnectionError`**: check `REDIS_URL`. Upstash URLs start with `rediss://` (two s's).
- **`ModuleNotFoundError`**: the notebook is not using the `.venv` kernel. Pick it from the kernel selector at the top right.
- **`jupyter` is not recognized**: the venv is not active. Activate it (step 2) and run `jupyter notebook` again.
