# Basic Chatbot — Real-Time Data Search

An [n8n](https://n8n.io) chatbot workflow that answers user questions using live web search, instead of relying only on the model's training data.

## What it does

1. **When chat message received** — n8n chat trigger, exposes a chat UI/webhook for users to talk to the bot.
2. **AI Agent** (GPT-4o-mini) — the reasoning core. It decides when a question needs current/real-time information and calls the search tool accordingly.
3. **Simple Memory** — keeps the last 10 messages of conversation context so follow-up questions make sense.
4. **SerpAPI tool** — lets the agent query Google Search in real time and bring results back into its answer (news, prices, current events, etc.).

## Architecture

```
When chat message received → AI Agent (GPT-4o-mini) → reply
                                   │        │
                          Simple Memory   SerpAPI (real-time search tool)
```

## Tech / Services used

| Component | Purpose |
|---|---|
| n8n | Workflow orchestration + chat trigger |
| OpenAI GPT-4o-mini | Chat agent reasoning |
| SerpApi | Real-time Google search tool |

## Setup

1. Import `basic-chatbot-realtime-data-search.json` into n8n.
2. Set up credentials:
   - **OpenAI account** — your OpenAI API key.
   - **SerpAPI account** — API key from [serpapi.com](https://serpapi.com).
3. Activate the workflow and open the chat trigger's webhook/test URL to talk to the bot.
