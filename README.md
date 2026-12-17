# AI WhatsApp Chatbot

A WhatsApp assistant that answers citizens' questions about the Personería de Medellín, the city's human rights and
public oversight office. It runs Llama 3 locally and grounds its answers in the office's public FAQ using retrieval
(RAG).

We built it as a personal project in 2024, and it has no official link to the Personería. Beyond the chatbot itself, we
wanted to find out which retrieval setup worked best, so we tested 18 of them.

## How it works

```mermaid
flowchart LR
    U[WhatsApp user] <--> T[Twilio]
    T --> A[FastAPI webhook]
    A --> R[Retriever<br/>FAISS or Chroma]
    R --> L[Llama 3<br/>on Ollama]
    L --> A
    A --> T
    A <--> P[(PostgreSQL)]
    F[Personería FAQ page] -.->|chunks + embeddings| R
```

1. Twilio sends each incoming message to `POST /webhooks/whatsapp/message`.
2. The API finds or creates the user and their conversation in PostgreSQL.
3. The retriever picks the FAQ passages closest to the question, and Llama 3 answers from them and the conversation
   history.
4. The reply goes back through Twilio, and both messages are saved.

Only one conversation is active at a time, because the model runs on a single machine. Other users get a "please wait"
message. A conversation ends when the user sends `finalizar` or after one hour.

## What we tested

We combined 3 embedding models, 3 chunk sizes and 2 vector stores, always with Llama 3 at temperature 0. Each of the 18
setups answered about 30 questions, and we scored the answers against reference texts from the Personería's website.

The best setup was `nomic-embed-text` with 1,000-character chunks on FAISS, which came first on all three metrics. It's
the one the API uses. These are the best chunk size and store for each embedding model, by BERTScore F1:

| Embedding model | Chunk size | Store | BERTScore F1 | ROUGE-1 | BLEU |
|---|---|---|---|---|---|
| **`nomic-embed-text`** | **1,000** | **FAISS** | **0.758** | **0.443** | **0.171** |
| `mxbai-embed-large` | 1,500 | Chroma | 0.711 | 0.345 | 0.066 |
| `llama3` | 500 | FAISS | 0.681 | 0.281 | 0.039 |

Full results are in [`tabulated_results/all.csv`](modules/model-testing/tabulated_results/all.csv), with charts in
[`visualized_results/`](modules/model-testing/visualized_results).

**Read these numbers as a hint, not a ranking:**

- Each setup got its own random sample of questions, so part of the difference comes from the questions.
- The prompt template receives its two arguments in the wrong order, so the question was labeled as context and the
  context as question. This affected every setup.
- Some questions cover topics, such as the office's history, that aren't on the FAQ page the retriever reads.

We also wrote a QLoRA fine-tuning script for Llama 2 7B. The API uses retrieval with Llama 3 instead.

## What's in the repo

| Folder in `modules/` | What it does |
|---|---|
| [`api`](modules/api) | Webhook, conversations and the RAG assistant |
| [`scraping`](modules/scraping) | Collects the Personería's public content and turns it into 124 question and answer pairs |
| [`model-testing`](modules/model-testing) | Generates, scores and plots the answers of each setup |
| [`model-fine-tuning`](modules/model-fine-tuning) | QLoRA fine-tuning of Llama 2 7B |

## Running it

The project is kept as we left it in May 2024, so expect some setup work. You need Python 3.10, PostgreSQL,
[Ollama](https://ollama.com) and a Twilio account with the WhatsApp sandbox.

```sh
ollama pull llama3
ollama pull nomic-embed-text

cp .env.example .env      # fill it in, and add POSTGRES_HOST=localhost

cd modules/api
pip install -r requirements.txt
pip install ollama==0.1.9 faiss-cpu==1.8.0 langchain-text-splitters==0.0.1 beautifulsoup4==4.12.3
mkdir -p cache
uvicorn main:app --port 8000
```

Before the first message:

- Add a row named `santi-restrepo-poli/Llama-2-7b-chat-hf` to the `llms` table. The API looks for that name, even though
  it answers with Llama 3.
- Point the Twilio sandbox webhook to `/webhooks/whatsapp/message` on a public URL, such as an ngrok tunnel.

The Docker image doesn't work as is: it lacks the packages in the second `pip install` and has no access to Ollama.

## Authors

[Santiago Restrepo](https://github.com/Santiago-Restrepo) and [Juan Herrera](https://github.com/JuanHerrera8)
