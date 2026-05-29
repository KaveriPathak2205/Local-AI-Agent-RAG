# LocalAIAgentWithRAG
# 🍕 LocalAIAgentWithRAG

A fully **local** AI agent that answers questions about a pizza restaurant using **Retrieval-Augmented Generation (RAG)**. No cloud APIs, no API keys — everything runs on your own machine.

---

## What does it do?

You type a question like _"What do people think about the crust?"_ and the agent:

1. Searches a local database of real restaurant reviews for the 5 most relevant ones
2. Feeds those reviews + your question into a local AI model
3. Prints a grounded, context-aware answer — right in your terminal

Because it uses RAG, the AI only answers based on **actual reviews in the dataset**, not hallucinated opinions.

---

## Workflow Diagram

```
┌─────────────────────────────────────┐      ┌────────────────────────────────────────────┐
│         ONE-TIME SETUP              │      │              EVERY QUESTION                │
│                                     │      │                                            │
│  restaurant_reviews.csv             │      │  You type a question (CLI)                 │
│           │                         │      │           │                                │
│           ▼                         │      │           ▼                                │
│      vector.py                      │      │      Retriever                             │
│  (loads + chunks reviews)           │      │  (searches ChromaDB for top 5 matches) ◄──┼──┐
│           │                         │      │           │                                │  │
│           ▼                         │      │           ▼                                │  │
│  mxbai-embed-large (Ollama)         │      │  Prompt Template                           │  │
│  (converts text → vectors)          │      │  (reviews + question combined)             │  │
│           │                         │      │           │                                │  │
│           ▼                         │      │           ▼                                │  │
│      ChromaDB ──────────────────────┼──────┤      LLaMA 3.2 (Ollama)                   │  │
│  (local vector store on disk)       │      │  (generates the final answer)             │  │
└─────────────────────────────────────┘      │           │                                │  │
                                             │           ▼                                │  │
                                             │      Answer printed to terminal            │  │
                                             │           │                                │  │
                                             │           └── Loop: ask another question ──┘  │
                                             └────────────────────────────────────────────┘
```

---

## How it works — in plain English

**Step 1 — Building the knowledge base (runs once)**

The file `vector.py` reads all the restaurant reviews from the CSV. For each review, it uses an embedding model (`mxbai-embed-large`) to convert the text into a list of numbers (a "vector") that captures the meaning of that review. All these vectors are stored in a local database called **ChromaDB**, saved to a folder called `chrome_langchain_db` on your disk.

**Step 2 — Answering your question (runs every time)**

When you ask a question in `main.py`, the same embedding model converts your question into a vector. ChromaDB then finds the 5 reviews whose vectors are closest in meaning to your question — this is the "retrieval" part of RAG.

**Step 3 — Generating the answer**

Your question + the 5 retrieved reviews are combined into a prompt and sent to **LLaMA 3.2** (running locally via Ollama). The model reads the reviews and answers your question based on what real customers actually said. The answer is printed to your terminal, and you can keep asking questions in a loop.

---

## Tech Stack

| Component | Tool | What it does |
|---|---|---|
| **LLM** | LLaMA 3.2 via Ollama | Understands and answers questions in natural language |
| **Embedding model** | mxbai-embed-large via Ollama | Converts text into vectors for semantic search |
| **Vector database** | ChromaDB | Stores and searches review embeddings locally on disk |
| **RAG framework** | LangChain | Connects retrieval + prompt + LLM into one pipeline |
| **Data** | Pandas + CSV | Loads and parses the restaurant review dataset |
| **Runtime** | Python 3.10+ | Orchestrates the entire pipeline |

---

## Project Structure

```
LocalAIAgentWithRAG/
│
├── main.py                          # Entry point — the question-answer loop
├── vector.py                        # Builds the ChromaDB vector store from CSV
├── realistic_restaurant_reviews.csv # Dataset: 100+ pizza restaurant reviews
├── requirements.txt                 # Python dependencies
└── chrome_langchain_db/             # Auto-created: persisted ChromaDB on disk
```

---

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com) installed and running
- The following Ollama models pulled:

```bash
ollama pull llama3.2
ollama pull mxbai-embed-large
```

---

## Installation

```bash
# 1. Clone the repo
git clone https://github.com/KaveriPathak2205/Local-AI-Agent-RAG.git
cd Local-AI-Agent-RAG

# 2. (Recommended) Create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Make sure Ollama is running
ollama serve
```

---

## Usage

```bash
python main.py
```

You'll see a prompt like:

```
-------------------------------
Ask your question (q to quit):
```

Type any question about the restaurant, for example:

- _"What do customers say about the pizza crust?"_
- _"Are people happy with delivery times?"_
- _"Is the restaurant worth the price?"_

Type `q` to exit.

> **Note:** On first run, `vector.py` will build the ChromaDB database automatically. This takes a few seconds. Subsequent runs skip this step and load the existing database.

---

## How RAG improves the answers

Without RAG, the LLM would answer from its general training knowledge ("pizza crusts are usually made of flour and yeast..."). With RAG, the LLM answers from the actual reviews in the dataset — so it gives you specific, grounded responses like _"Several customers praised the crispy outside and chewy inside of the crust, particularly the signature pepperoni pizza."_

---

## Dependencies

```
langchain
langchain-ollama
langchain-chroma
pandas
```

---

## License

MIT
