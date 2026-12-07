# HR Policy RAG Assistant

An HR chatbot that answers employee questions from real policy documents, with citations, and says "I don't know" when the documents don't cover the question.

It uses RAG (Retrieval-Augmented Generation): find the relevant policy text first, then have the LLM answer only from it.

## Install

```bash
git clone https://github.com/spor4adi/hr-policy-rag-assistant.git
cd hr-policy-rag-assistant
uv venv hr-rag
source hr-rag/bin/activate
uv pip install -r requirements.txt
cp .env.example .env   # then fill in your own values
```

Requirements: Python 3.11+, a Google Cloud project with billing and the Vertex AI, Cloud Storage and Model Armor APIs enabled, and free accounts for Jina AI, Qdrant Cloud and Groq (LangSmith is optional).

Set these in `.env` (never commit this file):

```
PROJECT_ID, LOCATION, REGION, GCS_BUCKET_NAME
JINA_API_KEY, QDRANT_URL, QDRANT_API_KEY, QDRANT_COLLECTION_NAME
GROQ_API_KEY
LLM_MODEL_NAME            # a current Gemini Flash model ID
LANGSMITH_API_KEY, LANGSMITH_TRACING, LANGSMITH_PROJECT   # optional
```

## Features

- **Cited answers from policy documents:** parses PDF, DOCX, PPTX and TXT files, chunks and embeds them, and stores them in Qdrant.
- **Hybrid search and re-ranking:** dense (meaning) plus BM25 (keyword) retrieval, then a Jina reranker picks the best passages.
- **Agent with memory:** a LangChain/LangGraph agent decides when to search, and remembers earlier turns in a conversation.
- **Three guardrail layers:** Vertex AI Model Armor screens inputs and outputs, a category filter plus relevance floor keeps non-HR data out of reach, and an identity lock in the system prompt stops persona attacks.
- **Semantic cache:** reuses answers to near-identical questions to save cost.
- **Model fallback:** Gemini on Vertex AI is the primary model, with Groq as an automatic fallback through LiteLLM.
- **Evaluation and red-teaming:** `evaluate.py` scores correctness and groundedness with an LLM judge in LangSmith, and `redteam_test.py` runs adversarial prompts.
- **Deployed on Google Cloud Run:** Docker image, Google OAuth login with an employee allow-list, secrets in Secret Manager.

## Usage

```bash
# 1. Load the policy documents into Qdrant (once)
python ingest.py

# 2. Ask questions in the terminal
python main.py

# 3. Or use the chat UI
streamlit run app.py

# Quality checks
python evaluate.py        # correctness + groundedness, results in LangSmith
python redteam_test.py    # adversarial prompts
```

Deploy to Cloud Run (needs your own `deploy.env.yaml` and a `streamlit-auth` secret in Secret Manager):

```bash
gcloud run deploy hr-rag-assistant \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated \
  --set-secrets=/app/.streamlit/secrets.toml=streamlit-auth:latest \
  --env-vars-file=deploy.env.yaml
```

The service is public at the network level. The real gate is the app's Google login plus the `ALLOWED_EMPLOYEE_EMAILS` allow-list.

## Contributing

Fork, create a branch, and open a pull request.
