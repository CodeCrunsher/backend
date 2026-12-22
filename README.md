# Batcomputer API

The backend for a Batman themed dashboard. It stores messages in SQLite and answers them as Oracle using a Llama model on Groq.

## Run it

```
pip install -r requirements.txt
copy .env.example .env
uvicorn main:app --reload
```

Put your Groq key in `.env`. The endpoints are `GET /messages` and `POST /messages`.

## Built with

Python, FastAPI, SQLite and the Groq API.
