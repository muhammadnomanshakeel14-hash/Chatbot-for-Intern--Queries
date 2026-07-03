# Intern Support Console — Chatbot for Intern Queries

A GenAI support chatbot that answers intern questions about task submissions,
deadlines, revisions, certificates, and program policy — grounded in a real
retrieval pipeline (RAG), not a hardcoded FAQ script.

Built for the Internee.pk **"Chatbot for Intern Queries"** task: natural
language understanding, knowledge-base grounding, FAQ + task-guideline
support, and a 24/7-ready deployable assistant.

---

## How it works

```
 intern question
       │
       ▼
 embed query (OpenAI text-embedding-3-small)
       │
       ▼
 cosine-similarity search over knowledge_base.json  ──▶  top 4 relevant entries
       │
       ▼
 inject entries into system prompt as grounded context
       │
       ▼
 gpt-4o-mini answers ONLY from that context, streamed
 token-by-token back to the browser over Server-Sent Events
       │
       ▼
 UI renders the answer + the source chips it was grounded in
```

This is a genuine RAG pipeline, not keyword matching: the assistant can't
answer outside its knowledge base, and every answer shows exactly which
knowledge-base entries it pulled from — so the intern (and the reviewer) can
verify the answer isn't invented.

**Stack:** Flask (API + serving) · OpenAI API (embeddings + chat) · vanilla
HTML/CSS/JS frontend, streamed via SSE. This matches the tools called out in
the task brief (OpenAI API, Flask), while keeping the whole thing a single
deployable app with no separate frontend build step.

---

## Project structure

```
intern-chatbot/
├── backend/
│   ├── app.py                  # Flask app: RAG pipeline + streaming chat API
│   ├── knowledge_base.json     # 23 FAQ/policy entries across 9 categories
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── index.html              # Chat console UI
│   ├── style.css               # Cinematic dark "ops console" theme
│   └── script.js                # Streaming chat logic, sources, quick prompts
└── README.md
```

## Setup

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env        # then add your real OPENAI_API_KEY
python app.py
```

Open **http://localhost:5000** — Flask serves both the API and the frontend,
so there's nothing else to run.

On first request, the app embeds the knowledge base and caches the result to
`kb_embeddings_cache.json` so restarts are instant and don't re-spend API
calls. Delete that file any time you edit `knowledge_base.json` to force a
re-index (it also auto-invalidates via a content fingerprint).

## Customizing the knowledge base

Edit `backend/knowledge_base.json`. Each entry is:

```json
{
  "id": "sub-001",
  "category": "Task Submission",
  "title": "How do I submit a completed task?",
  "content": "The actual answer text the model is allowed to use."
}
```

Swap in Internee.pk's real policy text, task-guideline docs, or FAQ content
here — the retrieval and citation logic works with any content as long as it
follows this shape. No code changes needed to add, remove, or edit entries.

## Notes on the two other listed tools (Rasa / Dialogflow)

The brief lists Rasa and Dialogflow as optional tooling alongside Flask and
the OpenAI API. This build uses an LLM-based RAG approach instead of an
intent-based framework like Rasa/Dialogflow, because policy questions like
"how many revisions am I allowed" or "can I switch tracks" don't reduce well
to a small fixed set of intents — a generative model grounded in real
knowledge-base text handles open-ended phrasing far better and needs no
manually-authored intent/entity training data. If a strict intent-classification
layer is required for the submission, Rasa's NLU could sit in front of this
same Flask API as an additional routing step without changing the retrieval
or knowledge base underneath it.

## Deployment

Any host that runs a Python/Flask app works (Render, Railway, a small VPS,
etc.). Set `OPENAI_API_KEY` as an environment variable, run with a production
WSGI server instead of `python app.py` directly, e.g.:

```bash
pip install gunicorn
gunicorn -w 2 -b 0.0.0.0:5000 app:app
```

Streaming responses require the deployment platform to support long-lived
HTTP connections / SSE — most modern PaaS providers do by default.
