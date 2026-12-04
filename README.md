# Company Policy RAG Chatbot (Hindi)

A Hindi chatbot that answers employee questions about leave, salary and office hours **only from the company policy text**, and replies "मुझे नहीं पता" (I don't know) when the answer is not in the policy.

🔗 **Live demo:** https://rag-chatbot-gcc8r4o8uzmtqjn2qeqrup.streamlit.app

![App screenshot](screenshot.jpeg)

## Why

HR teams answer the same policy questions again and again. Grounding every answer in the policy text keeps replies accurate and stops the model from inventing rules.

## How It Works

1. The policy is split into short chunks (one rule per chunk).
2. Each chunk is embedded with `gemini-embedding-001` and stored in ChromaDB using cosine distance.
3. The question is embedded and the 2 closest chunks are retrieved.
4. Gemini answers using only those chunks; the prompt tells it to say "मुझे नहीं पता" when the context has no answer.
5. Chat history is kept in Streamlit session state, and API errors are shown as a message instead of crashing the app.

## Tech

Python · Gemini API (`google-genai`) · ChromaDB · Streamlit · Streamlit Community Cloud

## Run Locally

```bash
pip install -r requirements.txt
# put your key in .streamlit/secrets.toml:
# GEMINI_API_KEY = "your-key"
streamlit run app.py
```

## Limitations and Next Steps

- The knowledge base is 5 sample policy rules written in `app.py`; next step is loading a real policy PDF or text file.
- The vector index is in memory and is rebuilt on every start.
- No automated evaluation yet; planned: a test set of paraphrased questions scored with hit-rate and MRR, as done in my [FAQ bot project](https://github.com/umeshgurjar914042-creator/capstone-faq-bot).
